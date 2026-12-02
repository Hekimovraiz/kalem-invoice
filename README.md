# Kalem

Tek dosyalık, kayıt gerektirmeyen fatura / teklif / proforma oluşturucu.
Single-file invoice, quote and proforma generator. No sign-up, no dependencies.

- Diller / Languages: TR · AZ · EN · RU
- 6 para birimi (₺ ₼ $ € £ ₽), satır bazlı KDV/ƏDV/VAT/НДС, indirim
- A4 PDF çıktı, 2 şablon, 6 renk, logo
- Kayıtlı müşteriler, tek tıkla kopya, JSON yedekleme/geri yükleme
- Veriler yalnızca tarayıcıda (localStorage) saklanır

## Yayınlama / Deploy

GitHub Pages: **Settings → Pages → Branch: `main` / root**. Site `https://<kullanıcı>.github.io/<repo>/` adresinde açılır.
Dil bağlantıları: `?lang=tr`, `?lang=az`, `?lang=en`, `?lang=ru`.

## Ödeme ayarı / Payments

`index.html` içindeki `CONFIG` bölümüne Stripe (veya benzeri) ödeme linklerini ve `contactEmail` adresini yaz.
Link boşsa Pro/Ekip düğmeleri bekleme listesi penceresini açar.
