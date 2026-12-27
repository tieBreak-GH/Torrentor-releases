# Torrentor Gizlilik Politikası / Privacy Policy

**Son güncelleme / Last updated:** 26 Aralık 2026
**Yayıncı / Publisher:** Samoyed Labs

---

## Türkçe

Torrentor kişisel veri toplamaz. Hesap, telemetri, reklam, analiz ya da hata raporu gönderimi yoktur.

### Uygulamanın yaptığı ağ bağlantıları

Torrentor bir BitTorrent istemcisidir. Çalışması için aşağıdaki bağlantıları kurar:

| Bağlantı | Ne gönderilir | Ne zaman |
| :--- | :--- | :--- |
| Eşler (peers) | Eklediğiniz torrentlerin parçaları ve info hash'leri; IP adresiniz ve portunuz eşlere görünür | Torrent etkinken |
| Tracker'lar | Torrentin info hash'i, IP adresiniz, portunuz ve aktarım miktarları | Torrent etkinken |
| DHT ağı | Aradığınız torrentlerin info hash'leri ve IP adresiniz | Uygulama açıkken |
| Yerel ağ (LSD, UPnP, NAT-PMP, PCP) | Yerel ağdaki eşlere ve modeminize duyuru; port yönlendirme isteği | Ayarlarda açıksa |
| Güncelleme denetimi | GitHub'a sürüm sorgusu (IP adresiniz GitHub'a görünür) | Açılışta ve günde bir; Ayarlar'dan kapatılabilir |
| IP engelleme listesi | Sizin girdiğiniz adrese indirme isteği | Yalnızca bu ayarı açarsanız |

BitTorrent protokolünün doğası gereği IP adresiniz aynı torrenti paylaşan herkese görünür.

**Ayarlar → Bağlantı'daki SOCKS5 proxy IP adresinizi tam olarak gizlemez.** Yalnızca giden TCP eş bağlantıları ve HTTP(S) tracker istekleri proxy'den geçer. DHT, UDP tracker'lar, uTP, yerel ağ keşfi (LSD), UPnP ve gelen bağlantılar doğrudan gider. IP adresinizi gizlemeniz gerekiyorsa bütün trafiği geçiren bir sistem VPN'i kullanın. macOS'ta uygulamayı ayrıca VPN'in ağ arayüzüne bağlayabilirsiniz; Windows'ta bu seçenek yoktur.

### Cihazınızda saklanan veriler

Ayarlar, torrent listesi, devam etme verileri, dosya öncelikleri ve günlük dosyaları yalnızca bilgisayarınızda, uygulamanın veri ve günlük klasörlerinde tutulur. Hiçbiri bize gönderilmez. Uygulamayı ve bu klasörleri silerek tamamını kaldırabilirsiniz. Windows'ta kurulum paketi ve Ayarlar'daki "Onar" düğmesi, `.torrent` dosyaları ile magnet linklerinin uygulamada açılması için kullanıcı kayıt defterine girdi yazar; kaldırıcı bunları siler.

### İletişim

Sorularınız için: https://github.com/tieBreak-GH/Torrentor-releases/issues

---

## English

Torrentor does not collect personal data. There are no accounts, telemetry, ads, analytics or crash reports.

### Network connections the app makes

Torrentor is a BitTorrent client. To work, it makes these connections:

| Connection | What is sent | When |
| :--- | :--- | :--- |
| Peers | Pieces and info hashes of torrents you add; your IP address and port are visible to peers | While a torrent is active |
| Trackers | The torrent's info hash, your IP address, port and transfer totals | While a torrent is active |
| DHT network | Info hashes of torrents you look up and your IP address | While the app runs |
| Local network (LSD, UPnP, NAT-PMP, PCP) | Announcements to peers on your LAN and to your router; a port-forwarding request | When enabled in Settings |
| Update check | A version request to GitHub (your IP address is visible to GitHub) | At start-up and once a day; can be turned off in Settings |
| IP blocklist | A download request to the address you enter | Only if you turn this setting on |

By the nature of the BitTorrent protocol, your IP address is visible to everyone sharing the same torrent.

**The SOCKS5 proxy in Settings → Connection does not fully hide your IP address.** Only outgoing TCP peer connections and HTTP(S) tracker requests go through the proxy. DHT, UDP trackers, uTP, local peer discovery (LSD), UPnP and incoming connections stay direct. If you need to hide your IP address, use a system-wide VPN that carries all traffic. On macOS you can additionally bind the app to the VPN's network interface; Windows does not offer this option.

### Data stored on your device

Settings, the torrent list, resume data, file priorities and log files stay on your computer, in the app's data and log folders. None of it is sent to us. Removing the app and these folders removes all of it. On Windows, the installer and the "Repair" button in Settings write entries to your user registry so that `.torrent` files and magnet links open in the app; the uninstaller removes them.

### Contact

For questions: https://github.com/tieBreak-GH/Torrentor-releases/issues
