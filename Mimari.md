# 🧠 Mimari / Architecture

T-PrimeRes, Chrome Extension Manifest V3 yapısında düz JavaScript kullanır. Framework, build adımı ve harici bağımlılık yoktur. 🪶

## Dosya haritası / File map

| Dosya | Görev |
|---|---|
| manifest.json | MV3 tanımı, izinler, host yetkileri, ikonlar |
| background/service-worker.js | Toolbar rozetini günceller |
| content/probe.js | Sayfanın MAIN world'ünde MPD ve video ölçer |
| content/bridge.js | İzole world'de mesaj köprüsü, 2 sn'lik rozet döngüsü |
| popup/popup.html · css · js | Nothing temalı arayüz ve render mantığı |
| fonts/ | Doto, Space Grotesk, Space Mono (yerel TTF) |
| icons/ | 16 / 48 / 128 px ikonlar |
| screenshots/ | README ekran görüntüleri |
| test/popup-test.html | Gerçek ölçüm verisiyle popup testi |

## Veri akışı / Data flow

1. Kullanıcı düğmeye tıklar → popup `chrome.tabs.query` ile aktif sekmeyi alır.
2. Popup `GET_RESOLUTION` mesajını izole world'deki bridge'e gönderir.
3. Bridge, aynı pencere özel etiketli postMessage isteği yayınlar (TAG: primeres v1).
4. MAIN world'deki probe isteği yakalar ve ölçümü yapar.
5. Probe cevabı geri postMessage eder; bridge popup'a iletir.
6. Popup hero sayı, gauge, veri satırlarını render eder.
7. Ayrı bir 2 saniyelik döngü, bridge'ten service worker'a RESOLUTION_UPDATE gönderir; rozet güncellenir.

## MPD yakalama / Capture

- XMLHttpRequest.prototype.open ve window.fetch monkey-patch ile .mpd istekleri izlenir.
- MPD yanıtı DOMParser ile XML'e çözülür; Representation değerlerinden genişlik, yükseklik, codec, FPS, HDR okunur.
- Kurtarma katmanı: performance.getEntriesByType("resource") içindeki .mpd URL'leri credentials omit ile yeniden okunur.

## Doğrulama / Verification

- videoWidth / videoHeight — o an çözülen gerçek kare.
- Sinema kırpma düzeltmesi: genişlik / yükseklik > 1.9 ise nominal sınıf genişlikten çıkarılır (1280 → 720, 1920 → 1080, 3840 → 2160).
- getVideoPlaybackQuality — düşen kare sayısı.

## Neden iki world? / Why two worlds?

Sayfanın XHR/fetch çağrılarına ve video elemanına yalnızca MAIN world erişebilir. İzole world ise tarayıcı API'lerine (chrome.tabs, chrome.runtime) erişir. Köprü bu iki dünyayı güvenli şekilde bağlar. 🔒

İlgili: [[Güvenlik]] · [[Kullanım]]