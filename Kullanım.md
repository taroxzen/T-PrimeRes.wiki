# ▶️ Kullanım / Usage

## Temel akış / Basic flow

1. Prime Video'da bir film veya dizi başlat. 🎥
2. Araç çubuğundaki sabitlenmiş T-PrimeRes düğmesine tıkla. 🖱️
3. Popup otomatik tarar; sonuç hazır gelir — ekstra tık yok. ✅
4. Toolbar rozeti, oynatma sırasında güncel yüksekliği gösterir. 🏷️

## Rozet anlamları / Badge meanings

| Rozet | Çözünürlük | Renk |
|---|---|---|
| 4K | 2160p ve üzeri | 🟢 Yeşil |
| 2K | 1440p | Beyaz |
| 1080 | 1920 × 1080 Full HD | Beyaz |
| 720 | 1280 × 720 HD | Beyaz |
| SD | 720p altı | 🟡 Sarı |

Rozet yaklaşık 2 saniyede bir güncellenir; popup açık olmasına gerek yoktur.

## Popup alanları / Popup fields

| Alan | Ne gösterir |
|---|---|
| Hero sayı | O anki nominal çözünürlük (ör. 720P) |
| SIGNAL / AVAILABLE | O anki ve MPD'deki maksimum çözünürlük |
| Segment çubuğu | 480P → 2160P aralığında doluluk |
| DIMENSIONS | Gerçek kare pikseli (ör. 1280 × 582) |
| MAX AVAILABLE | MPD maksimumu ve video representation sayısı |
| CODEC / HDR | H.264, HEVC, VP9, AV1 + HDR durumu |
| FRAME RATE | FPS |
| PLAYER STATE | Oynatma / duraklatma ve süre |
| SOURCE | Aktif alan adı |

## RE-SCAN 🔄

Oynatıcı geç başladıysa veya MPD yakalanamadıysa RE-SCAN düğmesine tıkla. Popup yeniden tarar; oynatıcıya geçip birkaç saniye beklemek gerekebilir.

## Sinema filmleri / Cinematic crop 🎞️

Sinema filmleri 2.2:1 kırpılmış kareyle gelir (ör. 1280 × 582). Bu durumda:

- Hero sayı, genişlikten nominal sınıfı geri çıkarır: 720P.
- DIMENSIONS gerçek pikseli gösterir.
- [CROP] notu eklenir.

## Desteklenen siteler / Supported sites

primevideo.com ve manifest.json içinde listelenen 17 amazon alan adı. Başka sitede çalışmaz. 🔒

İlgili sayfalar: Kurulum · Sorun Giderme · Güvenlik