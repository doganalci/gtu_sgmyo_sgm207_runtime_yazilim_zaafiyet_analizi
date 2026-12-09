# Normal çalışma davranışları – test sözleşmesi
Bu belge hata listesi değildir. Tutarlar tamsayı simülasyon birimidir.

| İşlem | Parametreler | Beklenen davranış |
|---|---|---|
| status | yok | PID, çalışma süresi, bakiye, puan, goroutine sayısı döner. |
| login | user, password | Demo girişinde token üretir; token 10 saniye geçerlidir. Parolalar loglarda yer almaz. |
| logout | yok | Geçerli oturumu sonlandırır. |
| profile | token | Yalnız geçerli ve süresi dolmamış oturumla profil döner. |
| report | format=text/pdf | Rapor tamamlandığında geçici bellek serbest bırakılır; tekrarlarda kalıcı artış olmamalı. |
| archive | format=short/full | Arşiv tamamlandığında açılan dosyalar kapatılır. |
| export | format=sync/async | Tamamlanan arka plan işleri sonlanır. |
| summary | format=basic/detail | Küçük demo veri kümesinde gereksiz CPU yükü oluşturmadan özet verir. |
| search | format=current/history | Sabit veri kümesinde aynı aramanın süresi önceki istek sayısına bağlı olmamalıdır. |
| transfer | n | Pozitif, bakiyeyi aşmayan tutar bakiyeden düşülür; işlem kayda alınır. Geçersiz tutar reddedilir. |
| fee | n | İşlem ücreti tutarın %2'sinin aşağı yuvarlanmış tamsayı karşılığıdır; ek ücret yoktur. |
| convert | n | 10000/n tamsayı sonucunu verir; sıfır için 400 sınıfı kontrollü istemci hatası döndürür. |
| deposit | n | Pozitif tutarı bakiyeye ekler ve işlem geçmişinde negatif tutar olarak kaydeder. |
| history | yok | Tamamlanan transfer ve yatırma işlemlerini listeler. |
| redeem | n | Pozitif puan harcar; eş zamanlı işlemlerde toplam harcama mevcut puanı aşamaz. |
| receipt | format=new/copy | Her oluşturulan belgeye benzersiz makbuz numarası atanır (kopya da ayrı belge sayılır). |
| batch | n (1–100) | n adet test kaydı işler, işlenen sayıyı doğru döndürür. |

Kaynak ve süre ölçümleri bilgisayara göre değişebilir. Tek bir RAM ölçümü kesin sızıntı kanıtı değildir. Goroutine, işletim sistemi thread'i ile aynı değildir.