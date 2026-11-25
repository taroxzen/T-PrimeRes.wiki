# 🔐 Güvenlik / Security

**Kısa cevap: Evet, güvenli.** Eklenti yalnızca Prime Video sekmesinde çözünürlük okur; veri toplamaz, dışarıya göndermez, hesabınıza erişmez. Kaynak kod tamamen açık ve denetlenebilir. ✅

## İzinler / Permissions — neden gerekli?

| İzin | Neden kullanılır |
|---|---|
| activeTab | Kullanıcı düğmeye bastığında aktif sekmenin adresini okumak için. |
| tabs | Aktif sekmenin URL'sini chrome.tabs.query ile almak için. Tüm sekmelerin geçmişi okunmaz. |
| scripting | İçerik betiklerinin Prime Video sayfasında çalışması için bildirildi. |
| host_permissions | Yalnızca primevideo.com ve listedeki 17 amazon alan adı. Başka siteye enjekte edilmez. |

Kurulum sırasında geçmiş, çerez, şifre veya konum izni istenmez. 🚫

## Ağ trafiği / Network

- Eklentinin kendi sunucusu yok. Analitik, telemetri, reklam veya raporlama çağrısı yok. 📴
- Tek olası ek istek: sayfanın zaten yüklediği .mpd DASH manifestinin yeniden okunması (manifest yakalanamadığında). Bu istek credentials omit ile yapılır — çerez gönderilmez, oturum bilgisi taşınmaz. 🍪🚫
- Video, ses veya kişisel veri indirilmez; yalnızca MPD'deki genişlik/yükseklik, codec, FPS ve HDR alanları okunur.

## Veri işleme / Data handling

- Ölçüm değerleri yalnızca bellekte tutulur (sayfa açıkken). localStorage, sessionStorage, chrome.storage kullanılmaz. 💾🚫
- Giriş bilgisi, ödeme bilgisi, arama geçmişi, konum, ekran görüntüsü veya tuş kaydı alınmaz. 🔒
- Popup ve rozet sadece sayı, codec ve alan adı gösterir. Hiçbir şey kaydedilmez, hiçbir yere gönderilmez.

## Kod ve yalıtım / Code & isolation

- Açık kaynak: GPL-3.0. Build adımı, minify/obfuscation yok. Kaynak kodu olduğu gibi okuyabilirsiniz. 🔍
- Uzak kod yok: eval, new Function, importScripts, sendBeacon, WebSocket veya CDN betiği yok. Manifest V3 CSP kurallarına uyar. 🚫
- İki katman: probe.js sayfanın MAIN world'ünde sadece MPD ve video okur; bridge.js izole world'de mesaj taşır. event.source !== window kontrolü ve özel primeres v1 etiketiyle filtrelenir. 🧩
- Yerel fontlar: Doto / Space Grotesk / Space Mono paketin içinde; Google Fonts'a canlı bağlantı yok. 🔤

## Kendiniz doğrulayın / Verify it yourself

1. manifest.json, background/, content/, popup/ dosyalarını okuyun — kod küçük ve sade. 📖
2. Brave → brave://extensions → eklentiyi yükleyin; Site erişimi ve izinleri görün. ⚙️
3. Geliştirici araçları → Network sekmesi: MPD dışında eklentiden çıkan isteğe bakın. 🌐
4. Sources sekmesinde uzaktan yüklenen betik olmadığını kontrol edin. 🔬

**Güvenli olduğunu iddia etmiyoruz, kanıtlıyoruz.** Kaynak açık, izinler sınırlı, ağ trafiği tek ve şeffaf. 🛡️

Lisans: GPL-3.0 — https://github.com/taroxzen/T-PrimeRes/blob/main/LICENSE