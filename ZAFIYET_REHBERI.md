# Potansiyel zafiyetler rehberi
Her takım 18 konuyu kendi içinde paylaştırır; dokuz öğrencinin her biri iki farklı konuyu araştırır ve her biri için küçük bir yetkili deney yapar. Bu liste gerçek hata listesi değildir.

| Konu | Nedir? | Genel tespit yöntemi |
|---|---|---|
| Memory Leak | Gereksiz belleğin tutulması | Bellek kullanımını ve tahsisleri zaman içinde inceleme |
| Resource Leak | Dosya/soket gibi kaynakların serbest bırakılmaması | Kaynak sayısı ve yaşam döngüsü |
| Thread/Goroutine Leak | Yürütme birimlerinin sonlanmaması | Yürütme birimi sayısı ve durumu |
| Uncontrolled Resource Consumption | Makul sınırların üzerinde kaynak kullanımı | Kontrollü kaynak ölçümü |
| Race Condition | Sonucun eş zamanlı yürütme sırasına bağlı hatalı değişmesi | Eş zamanlı ve tekrarlı testler |
| Deadlock | Karşılıklı kaynak bekleme nedeniyle ilerleyememe | Bekleme durumları ve yürütme izleri |
| Improper Input Validation | Girdi kurallarının yetersiz denetimi | Girdi sınıflarına verilen yanıtları karşılaştırma |
| Business Logic Error | İş kurallarına aykırı sonuç | Bağımsız hesaplama ve gereksinim karşılaştırması |
| Integer Overflow | Temsil aralığını aşan tamsayı hesabı | Sayısal sonuç ve tür sınırlarını inceleme |
| Off-by-one Error | Sayma veya sınırda bir birim sapma | Beklenen ve gerçekleşen sayı karşılaştırması |
| Improper Session Management | Oturum yaşam döngüsü kurallarının ihlali | Oturum davranışını gözlemleme |
| Broken Access Control | Yetki dışı kaynağa/işleme erişim | Yetkili test hesaplarıyla erişim kurallarını karşılaştırma |
| Sensitive Data Exposure | Korunması gereken verinin yetkisiz görünmesi | İzinli ortamda veri akışını inceleme |
| Improper Error Handling | Beklenmeyen durumların uygunsuz yönetimi | Yanıt, log ve devamlılığı inceleme |
| Sensitive Data Logging | Hassas bilgilerin güvensiz loglanması | Sentetik veriyle logları inceleme |
| Data Inconsistency | İlişkili verilerin uyuşmaması | İşlem öncesi/sonrası çıktı karşılaştırması |
| Performance Degradation | Benzer koşullarda zamanla yavaşlama | Tekrarlı süre ve kaynak ölçümü |
| Improper Rate Limiting | İstek sıklığı politikasının uygulanmaması | Güvenli sınırlar içinde politika ve yanıt karşılaştırması |

RAM artışı veya tek bir zaman aşımı tek başına kesin kanıt değildir. Bazı başlıklar yazılım doğruluğu veya performans hatasıdır.