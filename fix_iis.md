## 1.1. Проверьте, что IIS вообще жив
Откройте командную строку от имени администратора:

```
iisreset
net start w3svc
net start was
netstat -ano | findstr :80
netstat -ano | findstr :443
netstat -ano | findstr :3000
```

Что должно быть:

```
netstat -ano | findstr :80 — должна быть строка 0.0.0.0:80 ... LISTENING (IIS слушает 80)
netstat -ano | findstr :3000 — должна быть строка 127.0.0.1:3000 ... LISTENING или 0.0.0.0:3000 ... LISTENING (ваше приложение работает)
```

Порт 443 может пока не слушаться — настроим ниже

## 1.2. Проверьте журнал событий
Откройте eventvwr.msc → Журналы Windows → Приложение. Отфильтруйте по источникам IIS-W3SVC-WP и WAS. Если конфигурация IIS повреждена, там будет сообщение вида «Конфигурационный файл applicationHost.config имеет ошибку XML в строке N» или «Пул приложений DefaultAppPool был отключён из-за серии ошибок».
Это главный источник правды — сначала прочитайте, что именно сломано.

## 1.3. Проверьте целостность конфигурации
IIS парсит %windir%\system32\inetsrv\config\applicationHost.config при каждом запуске. Если вы редактировали его блокнотом и файл битый — от этого ломаются все сайты и пулы (поэтому 500/503 везде).
Проверьте XML — в командной строке:

```
cd %windir%\system32\inetsrv\config
powershell -Command "[xml](Get-Content applicationHost.config -Raw)" && echo XML_OK || echo XML_BROKEN
```

Если XML_OK — конфиг валиден, переходите к шагу 1.4.
Если XML_BROKEN — смотрите текст ошибки: там указана строка. Откройте файл в Notepad++ (не в блокноте), найдите строку, исправьте незакрытый тег или битый символ.
Перед любой правкой — обязательно сделайте копию:

```
copy %windir%\system32\inetsrv\config\applicationHost.config C:\backup_applicationHost.config
```
Если сломать конфиг в процессе правок — верните копию и запустите iisreset.
Если правили конфиг блокнотом, но XML валиден — файл всё равно мог быть сохранён в неверной кодировке. Проверьте в Notepad++: кодировка должна быть UTF-8 с BOM. Если «ANSI/UTF-8 без BOM» — пересохраните как UTF-8 with BOM.

## 1.4. Восстановите права на конфигурацию
Если права на папку config слетели (URL Rewrite не мог писать), WAS может отказываться стартовать:
Откройте Проводник → C:\Windows\System32\inetsrv\config
ПКМ → Свойства → Безопасность → Дополнительно
Если снизу строка «Включено наследование» — нажмите её (если «Отключено» — включите и унаследуйте от System32)
Убедитесь, что есть записи:
SYSTEM — Полный доступ
Администраторы (Administrators) — Полный доступ
IIS_IUSRS — Чтение и выполнение
Если записей нет — добавьте через «Добавить» → расширенные параметры → Тип: Разрешить → права как выше
Также проверьте права на C:\Windows\System32\inetsrv\config\schema\ — там лежат схемы модулей (включая rewrite и ARR). У IIS_IUSRS должно быть чтение.

## 1.5. Перезапустите и проверьте пулы
```
%windir%\system32\inetsrv\appcmd list apppools
%windir%\system32\inetsrv\appcmd list apppoolstate
```

Пул DefaultAppPool должен иметь состояние Started.
Если Stopped и не стартует — смотрите Event Viewer (шаг 1.2) на причину.
Запустите принудительно:
plain
%windir%\system32\inetsrv\appcmd start apppool DefaultAppPool
После этого откройте в браузере на сервере http://localhost — стандартная страница IIS должна открываться. Если открывается — IIS жив, переходим к настройке. Если нет — чините по сообщению из Event Viewer, не двигайтесь дальше.


## 2.1. Создайте папку сайта
```
mkdir C:\inetpub\proxysite
```

Создайте в ней файл C:\inetpub\proxysite\index.html с любым содержимым, например:

```
<h1>Proxy placeholder OK</h1>
```

Это нужно, чтобы отличать «сайт работает» от «прокси работает» на этапе отладки.
2.2. Права на папку
Сайту нужны права чтения на папку. В командной строке:

```
icacls C:\inetpub\proxysite /grant "IIS_IUSRS:(OI)(CI)R" /T
icacls C:\inetpub\proxysite /grant "IUSR:(OI)(CI)R" /T
```

Если пул работает под специальной учёткой — добавьте её так же.

## 2.3. Создайте пул приложений

```
%windir%\system32\inetsrv\appcmd add apppool /name:"ProxyPool" /managedRuntimeVersion:"" /managedPipelineMode:Integrated
```

Пустой managedRuntimeVersion = пул без .NET (No Managed Code). Ваше приложение — внешний exe, .NET-пул не нужен.

## 2.4. Создайте сайт и привязку 443
Убедитесь, что сертификат есть в хранилище. Посмотрите хранилище сертификатов машины:

```
powershell -Command "Get-ChildItem Cert:\LocalMachine\My | Select-Object Subject, Thumbprint, NotAfter"
```

Запишите отпечаток (Thumbprint) вашего сертификата. Потом:

```
%windir%\system32\inetsrv\appcmd add site /name:"ProxySite" /physicalPath:"C:\inetpub\proxysite" /bindings:"https/*:443:" /applicationPool:"ProxyPool"
```

⚠️ Если команда ругается на привязку (сайт уже создан в прошлых попытках) — сначала удалите старое:

```
%windir%\system32\inetsrv\appcmd delete site "ProxySite"
```

И повторите добавление.
Привязка вида https/*:443: означает: https на всех IP, порт 443, без имени хоста. Сертификат привяжем отдельной командой, где укажем отпечаток:

```
%windir%\system32\inetsrv\netsh http add sslcert ipport=0.0.0.0:443 certhash=ВАШ_ОТПЕЧАТОК appid={4dc3e181-e14b-4a21-b022-59fc669b0914}
```

appid — произвольный GUID (можете взять именно этот). Отпечаток — без пробелов, в нижнем регистре, в формате a1b2c3....
Проверить привязку:

```
netsh http show sslcert ipport=0.0.0.0:443
```

## 2.5. Уберите конфликты
Проверьте, кто ещё слушает 443 и 80:

```
netstat -ano | findstr :443
netstat -ano | findstr :80
```

Если старый Default Web Site тоже привязан на 443/80 — остановите его, чтобы не конфликтовал:

```
%windir%\system32\inetsrv\appcmd stop site "Default Web Site"
```

## 2.6. Проверьте заглушку

```
iisreset
```

Откройте на сервере https://server (или https://<ip>) в браузере. Должно открыться «Proxy placeholder OK» с зелёным замком. Если 500/503 — снова Event Viewer + шаг 1.3. Если замок жёлтый/серый — сертификат привязан неверно, перепривяжите.


## 3.1. Убедитесь, что прокси включён глобально
В IIS Manager → выберите узел сервера (самый верхний) → Application Request Routing Cache → Server Proxy Settings → галочка Enable proxy должна стоять → Apply.
Проверить из консоли:

```
%windir%\system32\inetsrv\appcmd list config -section:system.webServer/proxy
```

В выводе должно быть <proxy enabled="true" />. Если false — включите:

```
%windir%\system32\inetsrv\appcmd set config -section:system.webServer/proxy /enabled:"true"
```

## 3.2. Правило проксирования
Откройте IIS Manager → Sites → ProxySite → URL Rewrite → Add Rule(s)... → Reverse Proxy.
В диалоге согласитесь включить прокси, если спросит.
Send to: localhost
Port: 3000
Галочка Enable SSL offloading — оставьте включённой (тогда бэкенд получит заголовок X-Forwarded-Proto: https, приложение будет знать, что клиент зашёл по HTTPS).
В результате в C:\inetpub\proxysite\web.config появится примерно такое правило:

  ```
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <rule name="ReverseProxyInboundRule1" stopProcessing="true">
          <match url="(.*)" />
          <action type="Rewrite" url="http://localhost:3000/{R:1}" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

## 3.3. Проверьте права на web.config
Раз URL Rewrite падал из-за прав — проверьте, что в файле C:\inetpub\proxysite\web.config применились:
```
icacls C:\inetpub\proxysite\web.config
```
Если ACL битые/пустые — сбросьте и передайте заново:
```
icacls C:\inetpub\proxysite\web.config /reset
icacls C:\inetpub\proxysite\web.config /grant "IIS_IUSRS:R"
icacls C:\inetpub\proxysite\web.config /grant "IUSR:R"
```
## 3.4. Финальная проверка
```
iisreset
```
На сервере откройте https://localhost/somepath и https://server — должна открыться страница вашего приложения, а не заглушка.
Проверьте извне (с клиентской машины): https://server — зелёный замок, всё работает по HTTPS.
