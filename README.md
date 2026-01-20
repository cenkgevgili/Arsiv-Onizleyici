# Arşiv Görüntüleyici (macOS)

**Arşiv Görüntüleyici**, sıkıştırılmış arşivlerin (ör. ZIP/7z vb.) içindeki dosyaları hızlıca gözden geçirmenizi sağlayan bir **macOS masaüstü uygulamasıdır**. Uygulama, arşiv içeriğini listeleyip görsel/PDF gibi dosyaları pratik şekilde önizleme odaklı bir iş akışıyla sunmayı hedefler. Arşiv dosyanızı bilgisayara açmadan içeriğini görüntülüyebilirsiniz.  

> Bu repo, macOS `.app` paketinin iç yapısı (`Contents/`) ve/veya dağıtım çıktıları (DMG/ZIP) üzerinden yayınlanabilir.

---

## Özellikler

- Arşiv içeriğini görüntüleme ve dosyalar arasında hızlı gezinme
- Arşiv içerisindeki dosyaları isterseniz tek tek veya hepsini dışarı çıkarabilirsiniz.
- Görsel dosyalar için önizleme iş akışı
- PDF dosyaları için görüntüleme altyapısı (MuPDF tabanlı)
- Kurulum gerektirmeyen dağıtım: `.dmg` üzerinden **Applications** klasörüne sürükle-bırak

> Desteklenen arşiv formatları, uygulamanın build’ine göre değişebilir. Paket içinde 7z ekosistemine ait bileşenler bulunduğu için ZIP yanında 7z türü arşivler de hedeflenmiş olabilir.

---

## İndirme ve Kurulum

1. GitHub sayfasında **Releases** bölümüne gidin.
2. En son sürümdeki `Arşiv Görüntüleyici.dmg` dosyasını indirin.
3. DMG’yi açın ve uygulamayı **Applications** klasörüne sürükleyin.
4. Uygulamayı **Applications** içinden çalıştırın.

### Gatekeeper uyarısı olursa
Uygulama Apple tarafından notarize edilmediyse macOS ilk çalıştırmada uyarı gösterebilir:

- Uygulamaya sağ tıklayın → **Aç**
- veya Sistem Ayarları → **Gizlilik ve Güvenlik** → **Yine de Aç**

---

## Ekran Görüntüsü
<img width="1397" height="917" alt="SCR-20260120-uevn" src="https://github.com/user-attachments/assets/4de15515-0d71-47e4-bbd6-ecc5e4e0e3fc" />

