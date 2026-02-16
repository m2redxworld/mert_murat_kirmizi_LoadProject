## 📋 Test Senaryoları

### Senaryo 1: Ana Sayfa Erişilebilirliği ve Header Yüklemesi
* **Amaç:** n11.com ana sayfasının ve arama barını içeren header modülünün yüklenme performansını ölçmek.
* **Adım:** `https://www.n11.com` adresine HTTP GET isteği gönderilir.
* **Beklenen Sonuç:** HTTP 200 OK yanıtı alınmalı ve sayfa yüklenme süresi 2 saniyenin altında olmalıdır.

### Senaryo 2: Arama Fonksiyonu ve Sonuç Listeleme
* **Amaç:** Header'daki arama çubuğuna yazılan sorgunun sonuçları getirme ve listeleme hızını ölçmek.
* **Adım:** `/arama?q=laptop` sorgu parametresi ile GET isteği gönderilir.
* **Beklenen Sonuç:** Arama sonuç sayfası (listing page) başarıyla yüklenmeli, ilgili ürünler listelenmeli ve hata alınmamalıdır.

## 🛠 Kullanılan Araçlar ve Yapılandırma
* **Araç:** Apache JMeter
* **Kullanıcı Sayısı:** 1 (Virtual User)
* **Konfigürasyon:** Bot korumasını aşmak için `HTTP Header Manager` (User-Agent) ve `HTTP Cookie Manager` kullanılmıştır.