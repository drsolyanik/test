```
# ============================================
# Скрипт: блокировка неактивных учётных записей
# Требуется: модуль ActiveDirectory, права на Disable-ADAccount
# ============================================

# ---------- НАСТРОЙКИ ----------
$SourceOUs = @(
    "OU=Users,OU=Dept1,DC=domain,DC=local",
    "OU=Users,OU=Dept2,DC=domain,DC=local"
)

$DC        = "DC01.domain.local"   # <-- единственный контроллер для опроса
$DaysLimit = 90                    # <-- порог неактивности в дней
# --------------------------------

Import-Module ActiveDirectory -ErrorAction Stop

$Today      = Get-Date
$CutoffDate = $Today.AddDays(-$DaysLimit)

# Собираем пользователей из всех OU без дубликатов
$Users = foreach ($OU in $SourceOUs) {
    Get-ADUser -Filter { Enabled -eq $true } -SearchBase $OU -Properties SamAccountName
} | Sort-Object SamAccountName -Unique

Write-Host "Найдено пользователей: $($Users.Count) | Опрос ДК: $DC | Порог: $DaysLimit дн.`n" -ForegroundColor Cyan

foreach ($User in $Users) {

    $Sam = $User.SamAccountName

    # Один запрос — оба атрибута сразу
    $ADUser = Get-ADUser -Identity $Sam -Server $DC -Properties LastLogon, LastLogonTimestamp

    $LL  = if ($ADUser.LastLogon)          { [datetime]::FromFileTime($ADUser.LastLogon) }          else { $null }
    $LTS = if ($ADUser.LastLogonTimestamp) { [datetime]::FromFileTime($ADUser.LastLogonTimestamp) } else { $null }

    $LLDays  = if ($LL)  { [int](($Today - $LL).TotalDays)  } else { $null }
    $LTSDays = if ($LTS) { [int](($Today - $LTS).TotalDays) } else { $null }

    $LLStr  = if ($LL)  { "{0} ({1} дн.)" -f $LL.ToString("yyyy-MM-dd"),  $LLDays  } else { "— (никогда)" }
    $LTSStr = if ($LTS) { "{0} ({1} дн.)" -f $LTS.ToString("yyyy-MM-dd"), $LTSDays } else { "— (никогда)" }

    # Логика: блокируем ТОЛЬКО если ОБА превышают порог
    # Если какой-то атрибут пустой (никогда не входил) — считаем его превысившим
    $LLStale  = ($LLDays  -eq $null) -or ($LLDays  -gt $DaysLimit)
    $LTSStale = ($LTSDays -eq $null) -or ($LTSDays -gt $DaysLimit)

    if (-not ($LLStale -and $LTSStale)) {
        Write-Host ("{0,-20} | LL: {1,-25} LTS: {2,-25} | АКТИВЕН, пропускаем" -f $Sam, $LLStr, $LTSStr) -ForegroundColor Green
    }
    else {
        Write-Host ("{0,-20} | LL: {1,-25} LTS: {2,-25} | НЕАКТИВЕН -> БЛОКИРУЕМ" -f $Sam, $LLStr, $LTSStr) -ForegroundColor Yellow

        # === СТРОКА БЛОКИРОВКИ — закомментируй для теста ===
        Disable-ADAccount -Identity $Sam
        # ====================================================
    }
}

Write-Host "`nГотово. Проверено пользователей: $($Users.Count)" -ForegroundColor Cyan
```
