# CCNA Anki Kartları

CCNA ders tekrarı için 17 konu, 692 kart ve 40 diyagram.

Kurmak için tek bir dosya yeterli: **`CCNA-Tum-Konular.apkg`**. Kartlar, iki not türü ve diyagramların hepsi bu dosyanın içinde.

## Bu desteler nedir?

Ağ temellerinden routing, NAT ve güvenliğe kadar, derste işlenen CCNA konularını tekrar etmek için hazırlanmış kartlar. Ana fikirler:

- **Konu sırası derslerle aynı.** Desteler 01'den 17'ye, konuların derste işlendiği sırayla dizili.
- **Aşamalı sorular.** Her konu üç seviyede sorulur: önce terim (*"Buna ne denir?"*), sonra kavram (*"Neden böyle çalışır?"*), en sonda lab ve senaryo (*"Bu durumda ne yaparsın?"*). Terimi bilmeden üst seviye soruya geçilmesin diye.
- **Tek kart, tek bilgi.** Kartlar kısa tutuldu; arka yüzde cevap ve onu açan 2–4 madde var.
- **Diyagramlı senaryolar.** 40 diyagramla gerçek bir topoloji üzerinden düşünmek gerekiyor: root bridge ve bloklanan port bulmak, subnet hesaplamak, NAT tablosu okumak, rota seçmek gibi.
- **Doğrulanmış bilgi.** Derste anlatılanlar Cisco belgeleri, RFC'ler ve IEEE standartlarıyla karşılaştırılıp düzeltildi; derste eksik kalan bölümler bu kaynaklardan tamamlandı.
- **Komutlar Cisco IOS sözdizimiyle.** Örnek IP'ler özel ve dokümantasyon aralıklarından seçildi (192.168.x.x, 203.0.113.0/24 gibi).

Ders tekrarı için yazıldı. Sınavın derste işlenmemiş konularını kapsamaz, bu yüzden tek başına bir CCNA sınav hazırlığı yerine geçmez.

---

## 1. Dosyayı indir

1. Bu klasörde `CCNA-Tum-Konular.apkg` dosyasına tıkla.
2. Sağ üstteki **indir** düğmesine bas (⤓, "Download raw file").

Telefondan da aynı şekilde indirilir. Dosya İndirilenler klasörüne düşer.

> `.txt` dosyalarını içe aktarma, **.apkg'yi kullan.** Txt dosyaları diyagramları getirmez ve not türlerinin önceden kurulu olmasını ister.

---

## 2. Bilgisayar (Windows, macOS, Linux)

Anki'nin masaüstü sürümü ücretsizdir. Resmî indirme sayfası: **https://apps.ankiweb.net**

### Kurulum

| Sistem | Ne yapılır |
|---|---|
| **Windows** | Sayfadan Windows sürümünü indir, kurulum dosyasını çalıştır, "İleri"lerle bitir. |
| **macOS** | İşlemcine uygun sürümü indir (Apple Silicon: M1/M2/M3…, ya da Intel). `.dmg` dosyasını aç, Anki'yi **Applications** klasörüne sürükle. İlk açılışta uyarı çıkarsa Anki'ye sağ tıklayıp **Aç**'ı seç. |
| **Linux** | En kolay yol Flathub'daki sürüm (aşağıdaki komut, ya da yazılım mağazasında "Anki" ara). Alternatif: sayfadaki Linux paketini indirip içindeki talimatla kur. Dağıtımın kendi deposundaki `anki` paketi çoğu zaman eskidir. |

Linux için Flatpak ile kurulum:

```bash
flatpak install flathub net.ankiweb.Anki
```

### Desteyi içe aktar

1. Anki'yi aç.
2. **Dosya → İçe Aktar…** menüsüne gir. Kısayolu Windows/Linux'ta `Ctrl+Shift+I`, macOS'ta `Cmd+Shift+I`. İngilizce arayüzde menünün adı **File → Import…**.
3. `CCNA-Tum-Konular.apkg` dosyasını seç, açılan pencerede **İçe Aktar**'a bas.

Daha kısa yol: `.apkg` dosyasına çift tıkla, Anki açılıp desteyi kendisi alır.

---

## 3. Android (AnkiDroid)

Android uygulamasının adı **AnkiDroid**. Ücretsizdir ve Anki ile tam uyumludur.

### Kurulum

- **Google Play:** "AnkiDroid" diye ara ve kur.
- Play Store yoksa: **F-Droid** üzerinden ya da https://github.com/ankidroid/Anki-Android/releases adresinden.

### Desteyi içe aktar

**Yol 1: dosyadan**

1. `.apkg` dosyasını telefona indir (yukarıdaki 1. adım).
2. **Dosyalar / İndirilenler** uygulamasında dosyaya dokun ve **AnkiDroid** ile aç.
3. Gelen soruda **içe aktar / ekle**'yi onayla.

**Yol 2: uygulamanın içinden**

1. AnkiDroid'de deste listesindeyken sağ üstteki **⋮** menüsüne dokun.
2. **İçe aktar**'ı seç, ardından `CCNA-Tum-Konular.apkg` dosyasını seç.

> **iPhone'da:** resmî uygulamanın adı **AnkiMobile** ve ücretlidir. İçe aktarma Android'deki gibi yapılır: dosyayı AnkiMobile ile aç.

---

## 4. Bilgisayar ile telefonu eşitlemek (isteğe bağlı)

Aynı ilerlemeyi iki cihazda da görmek istersen:

1. https://ankiweb.net adresinden ücretsiz bir **AnkiWeb** hesabı aç.
2. Bilgisayarda Anki'de **Eşitle** düğmesine bas ve hesabınla giriş yap.
3. AnkiDroid'de de aynı hesapla giriş yapıp eşitle.

Böylece desteyi yalnızca bir cihaza aktarman yeter, öteki cihaza eşitlemeyle gelir. İki cihaza ayrı ayrı aktarırsan ilerlemeler birbirine karışmaz ama eşitleme sırasında hangi cihazdaki koleksiyonun geçerli olacağını sorabilir.

---

## 5. Nasıl çalışılır

- Deste listesinde **Güvenlik → CCNA** görünür. **CCNA**'ya tıklarsan 17 konunun hepsi karışık sorulur. Tek bir konuyu çalışmak için altındaki **01 … 17** destelerinden birini aç.
- Anki varsayılan olarak günde **20 yeni kart** gösterir. Bu hızla bütün kartlar yaklaşık 35 günde biter. Hızlandırmak istersen destenin yanındaki ⚙ → **Seçenekler** → **Yeni kartlar/gün** değerini artır.
- Kartlara cevap verdikten sonra dürüst ol: **Tekrar** (bilemedim), **Zor**, **İyi**, **Kolay**. Anki kartın ne zaman tekrar geleceğini bu cevaba göre ayarlar.

### Kart türleri

| Tür | Ne sorar |
|---|---|
| **Şıklı** | a–e şıklı soru. Arka yüzde yeşil "✔ Cevap" ve kısa açıklamalar var. |
| **Boşluklu** | Cümledeki `[.........]` boşluğa gelen terimi bul. |
| **Soru-cevap** | Açık uçlu soru. Önce kendi cümlelerinle cevapla, sonra kartı çevir. |

### Etiketle çalışmak

Her kartın etiketleri var: konu (`ccna::vlan`), tür (`tur::sikli`) ve seviye. Seviyeler:

- `seviye::1-terim`: tanımlar
- `seviye::2-konu`: kavramlar
- `seviye::3-lab`: senaryo ve komutlar

Sınav öncesinde yalnızca belirli kartları çalışmak için: deste seçiliyken **Özel Çalışma → Etikete göre çalış**. Örneğin sadece lab kartları için `seviye::3-lab` etiketini seç.

---

## 6. Güncelleme

Kartlar güncellendiğinde yeni `CCNA-Tum-Konular.apkg` dosyasını indir ve aynı şekilde içe aktar.

- Var olan kartlar güncellenir, **çalışma ilerlemen silinmez.**
- Yeni kartlar eklenir.
- Önceki desteyi silmene gerek yok.

---

## Konular

| # | Deste | Kart | Neleri kapsar |
|---|---|---|---|
| 01 | Ağ Temelleri | 42 | LAN/WAN, OSI ve TCP/IP katmanları, kapsülleme, frame, DNS, ARP, DHCP, default gateway |
| 02 | Ağ Cihazları | 45 | Switch (MAC tablosu, aging, flooding), router, firewall ve bölgeler, IDS/IPS, AP ve WLC, load balancer, NAS/SAN, SPAN |
| 03 | Kablolar ve Medya | 51 | UTP/STP, Cat sınıfları, RJ45, T568A/B, straight-through ve crossover, Auto MDI-X, fiber (SMF/MMF), transceiver, PoE |
| 04 | Topolojiler ve Mimariler | 43 | Star ve mesh, üç katmanlı model, collapsed core, spine-leaf, underlay/overlay, north-south trafik |
| 05 | WAN | 28 | Kiralık hat, hub-and-spoke, GRE, DMVPN, SD-WAN, PPP, MPLS |
| 06 | IPv4 Adresleme | 45 | Oktet, subnet mask, CIDR, network/host ID, sınıflar, RFC 1918, APIPA, loopback, unicast/multicast/broadcast |
| 07 | Subnetting | 42 | Blok boyutu, bit ödünç alma, network ve broadcast adresi bulma, host sayısı, VLSM, subnet zero, rota özetleme |
| 08 | IPv6 | 47 | Adres yapısı ve kısaltma, GUA, link-local, ULA, multicast, anycast, NDP, RA, SLAAC, DAD, EUI-64, geçiş yöntemleri |
| 09 | Cisco IOS Temelleri | 40 | Açılış süreci (POST, ROMMON), NVRAM/flash, running ve startup config, modlar, hostname, şifreler, vty, banner, config register |
| 10 | VLAN | 39 | VLAN oluşturma, access port, SVI, voice VLAN, inter-VLAN routing, router-on-a-stick, `show vlan brief` |
| 11 | Trunk | 34 | 802.1Q etiketi, ISL, native VLAN ve uyumsuzluk, DTP modları, izinli VLAN listesi, `show interfaces trunk` |
| 12 | EtherChannel | 32 | LAG ve Port-Channel, LACP ve PAgP modları, üye port koşulları, yük dağıtımı, durum bayrakları |
| 13 | Spanning Tree | 46 | Döngü sorunları, BPDU, root bridge seçimi, port rolleri ve maliyetler, port ID, PVST, RSTP, PortFast, BPDU Guard, Root Guard |
| 14 | Routing | 49 | Routing tablosu, AD ve metric, longest prefix match, statik/default/floating static rota, RIP, OSPF, EIGRP, BGP temelleri, ECMP |
| 15 | FHRP | 38 | Sanal IP ve MAC, HSRP (sürümler, priority, preempt, durumlar), VRRP, GLBP, tracking |
| 16 | NAT ve PAT | 42 | Inside/outside local ve global terimleri, statik NAT, dinamik NAT (pool), PAT (overload), çeviri tablosu, doğrulama komutları |
| 17 | Güvenlik ve Gizlilik | 29 | TLS, DoH, ECH, VPN, Tor, port security, MAC flooding, DHCP snooping, Dynamic ARP Inspection, ACL |
| | **Toplam** | **692** | |

`ccna-*.txt` dosyaları kartların düz metin hâlidir, `medya/` klasöründe de diyagramların SVG dosyaları durur. Kartları incelemek ya da düzenlemek isteyen bunlara bakabilir. Kurulum için yalnızca `.apkg` gerekir.
