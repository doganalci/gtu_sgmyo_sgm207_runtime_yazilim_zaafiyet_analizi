# Runtime analiz araçları
| Amaç | Windows | macOS / Linux |
|---|---|---|
| PID | Görev Yöneticisi > Ayrıntılar | ps -p PID |
| CPU, RAM | Görev Yöneticisi / Kaynak İzleyicisi | Etkinlik Monitörü, top -pid PID (macOS), top -p PID (Linux) |
| Açık kaynaklar | Kaynak İzleyicisi > CPU > İlişkili Tanıtıcılar | lsof -p PID |
| Log | Get-Content logs/server.log -Wait | tail -f logs/server.log |
| Log arama | Select-String -Path logs/server.log -Pattern 'operation' | grep 'operation' logs/server.log |
| HTTP | DevTools > Network, curl.exe | DevTools > Network, curl |
| Yanıt süresi | DevTools > Timing; Measure-Command | DevTools > Timing; time curl ... |

PID yerine sunucunun gösterdiği sayıyı yazın. Başlangıç ölçümü, kontrol deneyi, değiştirilen tek parametre ve sonuç ölçümünü kaydedin. Normal istek: `curl http://127.0.0.1:8765/api/status` (Windows'ta curl.exe). Ağ incelemesi yalnız loopback arayüzünde yapılır. Tüm araçları kurmak zorunlu değildir.