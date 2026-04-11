# Mamül Maliyet Sistemi

Reçete bazlı giydirilmemiş mamül maliyet hesabı — Ağırlıklı Ortalama & FIFO yöntemi.

## Özellikler

- ERP'den (Logo, Netsis vb.) alınan reçete CSV'sini direkt yükleme
- `+ Çıkan` / `- Giren` tür sütunu otomatik parse
- Hammadde fiyatlarını CSV veya manuel giriş
- Her mamül için ağırlıklı ortalama ve FIFO yan yana hesap
- FIFO katman detayı (hangi faturadan kaç birim tüketildi)
- Arama & filtreleme (247+ mamül için optimize)
- Türkçe karakter desteği (windows-1254 CSV okuma, UTF-16 LE export)
- CSV indir — Excel'de doğrudan açılır
- Veriler localStorage'da saklanır (sayfa yenilenince kaybolmaz)
- Dark mode desteği
- Tek HTML dosyası — sıfır bağımlılık

## Kullanım

### Lokal
```
# Doğrudan tarayıcıda aç
open index.html
```

### GitHub Pages
1. Repo oluştur
2. `index.html` dosyasını yükle
3. Settings → Pages → Branch: main → Save

### Vercel
1. Repo'yu Vercel'e bağla
2. Framework: **Other** seç
3. Output directory: `.` (root)
4. Deploy

## CSV Formatları

### Reçete CSV (ERP çıktısı)
```
Reçete Kodu;Reçete Açıklama;Tür;Stok Kodu;Stok Açıklama;Miktar Formülü;Birim
8682792207533;BASMATI PİRİNÇ 800 GR;- Giren;AB.ETK.076;ETİKET;1;AD
8682792207533;BASMATI PİRİNÇ 800 GR;+ Çıkan;8682792207533;BASMATI PİRİNÇ 800 GR;1;AD
```

### Fiyat CSV
```
stok_kodu;stok_adi;miktar;birim;birim_fiyat;fatura_no
HA.ORG.001;Organik İnek Sütü;1000;LT;45,50;F2024001
AB.KVZ.320;Boru Kavanoz 320cc;500;AD;8,20;F2024002
```

Virgül `,` veya noktalı virgül `;` ayırıcı — ikisi de desteklenir.
