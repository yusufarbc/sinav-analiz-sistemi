# 📊 Sınav Akademik Analiz Sistemi

Türkiye'deki ilk/orta/lise öğretmenleri ve okul idarecileri için hazırlanmış,
sınav sonuçlarını **soru soru** ve **kazanım kazanım** analiz eden ücretsiz web uygulaması.

[![Canlı Demo](https://img.shields.io/badge/Canlı%20Demo-GitHub%20Pages-1C4ED8?style=flat-square)](https://yusufarbc.github.io/sinav-analiz-sistemi/)
[![Lisans](https://img.shields.io/badge/Lisans-MIT-16A34A?style=flat-square)](LICENSE)

## Özellikler

- 🏫 Okul, ders ve sınıf bilgisi kurulumu
- 🎯 Kazanım & konu yönetimi (ünite bazlı gruplama, ağırlıklandırma)
- ❓ Soru havuzu — zorluk, soru türü, kazanım etiketleme, sıralama
- 👩‍🎓 Öğrenci puan girişi — Excel/Google Sheets'ten **kopyala-yapıştır** desteği, CSV içe aktarım
- 📐 Güçlük katsayısı (p) ve ayırt edicilik indeksi (d) hesaplama
- 📈 Konu ve kazanım bazlı başarı analizi, otomatik pedagojik öneriler
- 📊 Grafik ve ısı haritası görselleştirmeleri (Chart.js)
- 🖨️ Tarayıcıdan A4 uyumlu, yazdırılabilir rapor (`Ctrl+P`)
- 💾 JSON olarak dışa/içe aktarım — verinizi her zaman yedekleyin

## Gizlilik

**Tüm veriler yalnızca sizin tarayıcınızda saklanır.** Girilen öğrenci ve sınav
verileri hiçbir sunucuya gönderilmez; internet bağlantısı kesilse dahi uygulama
çalışmaya devam eder. Veriyi başka bir cihaza taşımak için sağ üstteki
**"Dışa Aktar"** düğmesiyle JSON yedeği alabilirsiniz.

## Kullanım

[Canlı demo](https://yusufarbc.github.io/sinav-analiz-sistemi/) adresini ziyaret
edin — kurulum, hesap veya internet bağlantısı gerekmez.

Tamamen çevrimdışı / yerel kullanmak isterseniz, uygulama içindeki footer'da yer
alan **"index.html İndir"** düğmesiyle dosyayı bilgisayarınıza kaydedip çift
tıklayarak doğrudan tarayıcınızda açabilirsiniz.

## Teknoloji

Proje tek bir `index.html` dosyası içinde yaşar — sunucu, veritabanı ya da
derleme adımı yoktur:

- Saf HTML / CSS / JavaScript (framework yok)
- [Chart.js](https://www.chartjs.org/) — grafikler
- [Tabler Icons](https://tabler.io/icons) — ikon seti
- `localStorage` — veri kalıcılığı

## Yerel Geliştirme

```bash
git clone https://github.com/yusufarbc/sinav-analiz-sistemi.git
cd sinav-analiz-sistemi
# index.html dosyasını doğrudan tarayıcıda açın, sunucuya gerek yoktur.
```

Her `main` dalına yapılan `push` işlemi, `.github/workflows/deploy.yml`
içindeki GitHub Actions iş akışıyla otomatik olarak GitHub Pages'e dağıtılır.

## Katkıda Bulunma

Hata bildirimi veya özellik isteği için lütfen bir
[Issue](https://github.com/yusufarbc/sinav-analiz-sistemi/issues) açın.

## Lisans

[MIT](LICENSE) © Yusuf Talha ARABACI
