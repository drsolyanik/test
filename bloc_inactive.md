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

# Список ДОСТУПНЫХ контроллеров (DMZ-контроллеры и недоступные — НЕ добавляем!)
$DCs = @(
    "DC01.domain.local",
    "DC02.domain.local"
)

$DaysLimit = 90   # <-- порог неактивности в днях
# --------------------------------

Import-Module ActiveDirectory -ErrorAction Stop

$Today      = Get-Date
$CutoffDate = $Today.AddDays(-$DaysLimit)

# Проверяем доступность каждого ДК из списка (непрерываем работу, если один лежит)
$ReachableDCs = @()
foreach ($DC in $DCs) {
    if (Test-Connection -ComputerName $DC -Count 1 -Quiet) {
        $ReachableDCs += $DC
    } else {
        Write-Warning "Контроллер $DC недоступен — пропускаем его в опросе"
    }
}

if ($ReachableDCs.Count -eq 0) {
    Write-Error "Ни один контроллер из списка недоступен. Работа прервана."
    exit 1
}

Write-Host "Опрашиваем ДК: $($ReachableDCs -join ', ')" -ForegroundColor Cyan

# Собираем пользователей из всех OU (без дубликатов, если OU вложены друг в друга)
$Users = foreach ($OU in $SourceOUs) {
    Get-ADUser -Filter { Enabled -eq $true } -SearchBase $OU -Properties SamAccountName
} | Sort-Object SamAccountName -Unique

Write-Host "Найдено пользователей: $($Users.Count)`n" -ForegroundColor Cyan

foreach ($User in $Users) {

    $Sam = $User.SamAccountName

    # --- Самый свежий lastLogon среди доступных ДК ---
    $LastLogon = $null
    foreach ($DC in $ReachableDCs) {
        try {
            $DCUser = Get-ADUser -Identity $Sam -Server $DC -Properties LastLogon -ErrorAction Stop
            if ($DCUser.LastLogon) {
                $LogonDT = [datetime]::FromFileTime($DCUser.LastLogon)
                if (-not $LastLogon -or $LogonDT -gt $LastLogon) {
                    $LastLogon = $LogonDT
                }
            }
        } catch {
            Write-Warning "Не удалось опросить $Sam на $DC : $_"
        }
    }

    # --- Дни неактивности ---
    if ($LastLogon) {
        $DaysInactive = [int](($Today - $LastLogon).TotalDays)
    } else {
        $DaysInactive = 9999   # никогда не входил
    }

    # --- Действие ---
    if ($DaysInactive -le $DaysLimit) {
        Write-Host ("{0,-20} | дней без активности: {1,-5} | АКТИВЕН, пропускаем" -f $Sam, $DaysInactive) -ForegroundColor Green
    }
    else {
        $LastLogonStr = if ($LastLogon) { $LastLogon.ToString("yyyy-MM-dd") } else { "никогда" }
        Write-Host ("{0,-20} | дней без активности: {1,-5} | неактивен (последний вход: {2}) -> БЛОКИРУЕМ" -f $Sam, $DaysInactive, $LastLogonStr) -ForegroundColor Yellow

        # === СТРОКА БЛОКИРОВКИ — закомментируй для теста ===
        Disable-ADAccount -Identity $Sam
        # ====================================================
    }
}

Write-Host "`nГотово. Проверено пользователей: $($Users.Count)" -ForegroundColor Cyan
```
