$svc = Get-WmiObject Win32_Service -Filter "Name='ServisAdı'"; if ($svc.ProcessId -ne 0) { taskkill /PID $svc.ProcessId /F }




$serviceName = "ServisAdı"
$service = Get-WmiObject -Class Win32_Service -Filter "Name='$serviceName'"
$pid = $service.ProcessId
if ($pid -ne 0) {
    taskkill /PID $pid /F
} else {
    Write-Host "Servis çalışmıyor veya PID bulunamadı."
}
