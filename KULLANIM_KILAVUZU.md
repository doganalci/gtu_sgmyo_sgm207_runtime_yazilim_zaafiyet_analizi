# Kullanım kılavuzu
ZIP paketinin tamamını yazma izniniz olan bir klasöre çıkarın.
- Windows x64: BASLAT-Windows.bat dosyasını çift tıklayın.
- macOS (Intel/Apple Silicon): BASLAT-macOS.command dosyasını açın.
- Linux x64/ARM64: terminalde ./BASLAT-Linux.sh çalıştırın.
- macOS/Linux izin hatasında klasör içerisinde `chmod +x BASLAT-* server/server-*` komutunu kullanabilirsiniz.

Terminalde PID ve adres göründüğünde http://127.0.0.1:8765 adresini tarayıcıda açın. Terminali açık tutun. Güvenlik uyarısında sistem korumalarını kapatmayın, eğitmene danışın. Port 8765 meşgulse eğitmene bildirin.

Demo giriş: student / demo123. Başlangıç bakiyesi 10000, puan 100. Tarayıcı istemcisinde işlem, n ve format alanları kullanılabilir. API biçimi: GET /api/<işlem>?n=10&format=... . Login için user/password, profile için token parametresi kullanılır. Login sonucu token istemciye otomatik gelir. Diğer işlemler bağımsız sentetik test fonksiyonlarıdır; bunlar için oturum zorunlu değildir.

Log: logs/server.log. Ctrl+C ile durdurup aynı başlatıcıyla yeniden başlatın; yeniden başlatma simülasyon durumunu sıfırlar ve logu yeniden oluşturur. Kanıtları önceden saklayın.

Yalnız localhost; en fazla 8 eş zamanlı istek; küçük ve kontrollü deneyler. Kaynak tüketimi artarsa sunucuyu durdurun.