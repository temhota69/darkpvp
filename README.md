[readme_md.md](https://github.com/user-attachments/files/36237995/readme_md.md)
# ⚔️ **DARK PVP — TAM ARŞİV & REALMS KURULUM REHBERİ**

> **📢 Duyuru:** *Realms projelerine ara verip farklı projelere yöneldiğim için **Dark PvP** sunucusuna ait tüm dünya, kaynak paketi ve davranış paketi dosyalarını açık olarak paylaşıyorum. Dosyaları kendi cihazınıza kurabilir veya doğrudan **Minecraft Realms** sunucunuza yükleyerek oynayabilirsiniz.*

### 📥 **İNDİRME BAĞLANTISI**
* Tüm gerekli arşiv dosyalarını sağ taraftaki **[`Releases`](../../releases)** sekmesinden doğrudan indirebilirsiniz.

---

# 📦 **PAKET İÇERİĞİ VE DOSYA YAPISI**

**Releases** bölümünde yer alan **3 ana dosya** ve sunucu içindeki görevleri aşağıda listelenmiştir:

| **Dosya Adı** | **Paket Türü** | **Sürüm** | **İçerik & Açıklama** |
| :--- | :--- | :--- | :--- |
| **`darkpvp.mcworld`** | **Dünya Dosyası** | **-** | **Arena**, **lobi** ve tüm harita yapılarını içeren ana dünya dosyası. |
| **`darkpvprp.zip`** *(veya `v2`)* | **Resource Pack (RP)** | **`0.0.1`** | Özel dokular, **Clean UI** arayüzleri, skor tablosu, özel mızrak/eşya modelleri, partiküller ve **PvP sesleri**. |
| **`darkpvpbp.zip`** *(veya `v2`)* | **Behavior Pack (BP)** | **`0.0.1`** | **Script API** tabanlı tüm oyun modları, özel mızrak mekanikleri, **Golden Head**, **Anti-Combat Escape** ve yönetim sistemleri. |

---

# ✨ **ÖNE ÇIKAN ÖZELLİKLER (SCRIPT & ADDON)**

Paket içerisinde **Bedrock Script API** (`@minecraft/server`) ile geliştirilmiş kapsamlı PvP ve sunucu sistemleri yer almaktadır:

### 🎮 **Oyun Modları**
* **FFA Arenaları:** **UHC**, **Crystal**, **NoDebuff**, **Mace**, **Apple**, **Sumo**, **SkyWars** ve **Midfight**.
* **Özel Modlar:** **1v1 Duel**, **TNT Run**, **TNT Tag** ve **Pillars of Fortune (PoF)**.

### 🗡️ **Kit & Eşya Sistemleri**
* **Kit Yönetimi:** Oyuncuların kendi kitlerini oluşturup düzenleyebileceği **Custom Kit** sistemi ve hazır kitler.
* **Özel Eşyalar:** Farklı materyallerde özel mızraklar (**`dp_*_spear`**), **Golden Head** ve özel üretim tarifleri.

### 🛡️ **Sunucu & Moderasyon Araçları**
* **Yönetim & İstatistik:** **Admin Menüsü**, **İstatistik (Stats) Menüsü**, **Seviye (Leveling)** sistemi ve özel **Skor Tablosu**.
* **Koruma & Moderasyon:** **Combat Escape** koruması, **Küfür Filtresi**, **Rapor**, **Mute** ve **Ban** sistemleri.

---

# 🛠️ **KURULUM & MINECRAFT REALMS YÜKLEME REHBERİ**

Paketleri ve dünyayı **Minecraft Realms** üzerine sorunsuz kurmak için sırasıyla aşağıdaki adımları izleyin:

## **1️⃣ Paketleri ve Dünyayı Minecraft'a Aktarma**

1. İndirdiğiniz **`darkpvprp.zip`** ve **`darkpvpbp.zip`** dosyalarının uzantılarını **`.mcpack`** olarak değiştirin *(Örn: **`darkpvprp.mcpack`** ve **`darkpvpbp.mcpack`**)*.
   > *💡 **Not:** **Mobil (Android/iOS)** kullanıcıları dosya yöneticisinden yeniden adlandırabilir; **Windows** kullanıcıları dosya gezgininden **"Dosya adı uzantıları"** seçeneğini aktif ederek değiştirebilir.*
2. Önce **`darkpvprp.mcpack`** ve **`darkpvpbp.mcpack`** dosyalarına, ardından **`darkpvp.mcworld`** dosyasına çift tıklayın *(veya **Minecraft** ile açın)*.
3. Oyun otomatik olarak açılacak ve **üç dosyanın da başarıyla içeri aktarıldığına** dair bildirim gösterecektir.

## **2️⃣ Dünya Ayarlarını Yapılandırma (Realms Öncesi Zorunlu Adım)**

Dünyayı **Realms**'e yüklemeden önce yerel cihazınızda şu ayarların aktif olduğundan emin olun:

1. Minecraft'ta **Oyna (Play)** menüsüne girin ve içeri aktarılan **Dark PvP** dünyasının yanındaki **Kalem (Düzenle)** simgesine tıklayın.
2. **Kaynak Paketleri (Resource Packs):** **`darkpvp Rp`** (**`v0.0.1`**) paketinin **Aktif** listesinde olduğundan emin olun.
3. **Davranış Paketleri (Behavior Packs):** **`Darkpvp bp`** (**`v0.0.1`**) paketinin **Aktif** listesinde olduğundan emin olun.
4. **Deneyler (Experiments):** Aşağı kaydırıp **`Beta APIs`** seçeneğini **mutlaka aktif hale getirin**.
   > *⚠️ **Uyarı:** **`Beta APIs`** ayarı açılmazsa sunucu scriptleri ve menüler çalışmayacaktır.*

## **3️⃣ Dünyayı Realms'e Yükleme**

1. **Oyna (Play)** menüsünden **Realms** sunucunuzun yanındaki **Kalem (Ayarlar)** simgesine tıklayın.
2. **Oyun (Game)** sekmesinin en altına inip **Dünyayı Değiştir (Replace World)** butonuna basın ve onaylayın.
3. Açılan dünya listesinden ayarlarını tamamladığınız **Dark PvP** dünyasını seçin.
4. Yükleme tamamlandığında sunucunuza giriş yapıp oynamaya başlayabilirsiniz.

> **💡 Realms İpucu:** *Oyuncuların sunucuya girerken özel dokuları ve arayüzleri sorunsuz görebilmesi için Realms ayarlarındaki **"Oyuncuların kaynak paketlerini kabul etmesini zorunlu kıl"** seçeneğini aktif tutmanız önerilir.*

---

# ⚙️ **TEKNİK GEREKSİNİMLER**

* **Minimum Minecraft Bedrock Sürümü:** **`1.21.100`** ve üzeri.
* **Script API Bağımlılıkları:**
  * **`@minecraft/server`:** **`2.13.0-beta`**
  * **`@minecraft/server-ui`:** **`2.5.0-beta`**
* **Zorunlu Dünya Ayarı:** **`Beta APIs`** *(Experiments altında aktif edilmelidir)*.

---

# 📄 **LİSANS & KULLANIM**

* Bu proje **toplulukla açık olarak** paylaşılmıştır. Kendi **Realms** sunucularınızda özgürce kullanabilir, düzenleyebilir ve geliştirebilirsiniz.
