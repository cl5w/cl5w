<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Claw / cl5w" width="100%">
</picture>

<p align="center">
  <a href="https://clw.bio/">clw.bio</a> · <a href="https://dynastyplugins.com">dynastyplugins.com</a> · <a href="https://discord.gg/wNCAaDpzve">Discord</a> · <a href="https://modrinth.com/organization/dyplugin">Modrinth</a> · <a href="README.md">English</a>
</p>

Ben Claw, Türkiye'den bir geliştiriciyim. Minecraft sunucu eklentileri geliştirdiğim [Dynasty Plugins](https://github.com/DyPlugin)'i yürütüyorum, kendim ihtiyaç duydukça da ağ ve Discord araçları yazıyorum. Eklenti sürümlerinde **Claww** adıyla da karşılaşabilirsiniz.

İşlerimin çoğu Java ile. Torvi C# ve Go ile yazıldı, Discord tarafı ise JavaScript ve TypeScript.

## Torvi

<img src="assets/torvi.png" width="250" align="right" alt="Torvi, Windows">

**[Torvi](https://github.com/cl5w/Torvi)**, Türkiye'de Discord'u engellemek için kullanılan türden SNI tabanlı DPI engellerini aşan küçük bir yerel proxy. TLS ClientHello paketini bölerek filtrenin alan adını okumasını engeller, adları DNS-over-HTTPS ile çözer ve bir site yine de bağlanmazsa farklı bir bölme yöntemi dener.

- Windows: kurulum ve sürücü gerektirmeyen 200 KB'ın altında tek bir exe, GitHub sürümlerinden kendini günceller
- Linux: amd64 ve arm64 için statik bir dosya
- Android: uygulama seçimi yapılabilen yerel bir VPN
- MIT lisanslı, GitHub Actions üzerinde derlenir

[İndir](https://github.com/cl5w/Torvi/releases/latest) · [Kaynak kod](https://github.com/cl5w/Torvi)

<br clear="right">

## Minecraft eklentileri

Hepsi [DyPlugin](https://github.com/DyPlugin) altında ve [Modrinth](https://modrinth.com/organization/dyplugin) üzerinde yayında.

| Eklenti | |
| --- | --- |
| [DyClaim](https://github.com/DyPlugin/DyClaim) | Güven seviyeleri ve isteğe bağlı ekonomiyle chunk tabanlı arazi koruması. Diğer eklentilerin bağlandığı temel. |
| [DyMarket](https://github.com/DyPlugin/DyMarket) | Vault desteği olan çok para birimli ekonomi, açık artırma evi, web mağazası kredi köprüsü ve DyClaim üzerinden arazi satışı ve kiralama. Tek bir SQLite dosyası, veritabanı sunucusu gerekmez. |
| [DyHomes](https://github.com/DyPlugin/DyHomes) | Rütbe limitli evler, warplar ve doğma noktası; güvenli ışınlanma, DyClaim güven entegrasyonu ve Folia desteği. |
| [DyRTP](https://github.com/DyPlugin/DyRTP) | Güvenli hedef kontrolleri, dünya profilleri, biyom seçimi ve arazi farkındalığıyla rastgele ışınlanma. |
| [DyDiscord](https://github.com/DyPlugin/DyDiscord) | Kendi botunuz üzerinden Minecraft sunucusunu Discord'a bağlar: hesap eşleştirme, sohbet köprüsü, rol eşitleme ve sunucu bildirimleri. |

Desteklenen sunucu sürümleri, ayarlar ve lisans her projenin kendi deposunda yazıyor.

## Diğer

- [Role Copy Bot](https://github.com/cl5w/discordRoleCopyBot): seçilen rol aralığını bir Discord sunucusundan diğerine kopyalar.

## İletişim

Eklenti desteği ve sorular için [DyHub Discord](https://discord.gg/wNCAaDpzve) sunucusuna gelebilirsiniz. Hata ve özellik istekleri için ilgili projenin deposunda issue açmanız en iyisi.