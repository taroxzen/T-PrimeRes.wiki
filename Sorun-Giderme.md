# 🩹 Sorun giderme / Troubleshooting ⚠️

## Hata kodları / Error codes

| Belirti | Anlamı | Çözüm |
|---|---|---|
| NO BRIDGE | Köprü yanıt vermedi | Prime Video sekmesini yenile; eklentiyi brave://extensions sayfasından yeniden yükle. |
| NO MPD | DASH manifesti yakalanamadı | Oynatıcıyı başlat, birkaç saniye bekle, RE-SCAN yap. |
| NO VIDEO | video elemanı bulunamadı | Oynatmayı başlat; reklam veya hazırlık ekranı bitene kadar bekle. |
| NOT PRIME VIDEO | Aktif sekme desteklenmeyen sitede | primevideo.com veya desteklenen amazon alanına geç. |
| TAB ERROR | Aktif sekmeye erişilemedi | Sekmeyi yenile, popup'ı tekrar aç. |
| DEGRADED | Çözünürlük 720p altı | MPD'de daha yüksek kalite yok veya bağlantı düşük; RE-SCAN dene. |

## Diğer yaygın durumlar / Other cases

| Belirti | Çözüm |
|---|---|
| Rozet görünmüyor | Eklentiyi araç çubuğuna sabitle. 📌 |
| Hero — / — | Video henüz yüklenmemiş; oynatmayı başlat. |
| CROP notu | Sinema filmi 2.2:1 kırpılmış; gerçek piksel DIMENSIONS satırında. |
| 1080P görünüyor ama video 872 px | MPD maksimumu nominal sınıf; hero o anki gerçek kareyi gösterir. |

## Sıfırlama / Reset

1. brave://extensions → T-PrimeRes → Yeniden yükle. 🔄
2. Prime Video sekmesini yeniden yükle (Ctrl+R).
3. Bir içerik başlat, 5 saniye bekle, düğmeye tıkla.

## Hâlâ sorun mu? / Still stuck?

GitHub Issues: https://github.com/taroxzen/T-PrimeRes/issues

İlgili: [[Kullanım]] · [[Mimari]] · [[Güvenlik]]