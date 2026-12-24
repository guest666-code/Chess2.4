# ♟️ SGM Satranç v3.0 — Nasıl Oynanır?

> ⚡ **Tek dosyalık, kurulumsuz satranç deneyimi:** İster arkadaşınla **yan yana (Pass & Play)**, ister **yapay zekaya karşı** oyna.

---

## 🚀 Hızlı Başlangıç

1. 📥 `index.html` (veya `.html`) dosyasını cihazına kaydet.
2. 🌐 Tarayıcıda (**Brave**, **Chrome** vb.) çift dokunarak aç.
3. ♟️ Taşın üzerine dokunup mor noktadaki hedef kareye basarak hamleni yap.

---

## 🎮 Oyun Modları

* 👥 **2 Kişilik Yan Yana (Pass & Play):** Cihazı ikinizin ortasına koy. **Oto Döndür: AÇIK** iken sıra değişince tahta `180°` döner, taşlar düz kalır.
* 🤖 **AI ile Oyna:** Butona her bastığında zorluk ekranı açılır:
  * 🟢 **Çok Kolay**
  * 🟩 **Kolay**
  * 🟡 **Normal**
  * 🟠 **Zor**
  * 🔴 **Çok Zor**
  * 💀 **İmkansız**

---

## 🎨 Temalar ve Görünüm

* 🪵 **Tahta Temaları:** Varsayılan **Ten–Kahve** (`Beyaz–Siyah`, `Mavi–Beyaz`, `Mor–Koyu Mor` seçenekleri mevcut).
* 🌑 **Arka Plan Temaları:** Varsayılan **Siyah** (`Mor`, `Kahve`, `Mavi`, `Gri`).
* 🧭 **Koordinatlar & Tepsiler:** Kenarlarda `a–h` / `1–8` koordinatları, üst/alt şeritlerde alınan taşlar ve puan avantajı (`+3`, `+9` vb.) görünür.

---

## 👑 Özel Satranç Kuralları

* 🏰 **Rok (Kısa / Uzun):** Şahı güvene alıp kaleyi oyuna sokmak için tek hamlede iki taş oynatma kuralıdır (şah ve kale daha önce oynamamış olmalı, araları boş olmalı, şah şahta olmamalı ve tehditli kareden geçmemelidir).
* 👻 **Geçerken Alma (En Passant):** Rakip piyon ilk hamlesinde iki kare ilerleyip piyonunun yanına gelirse, hemen sonraki hamlede çaprazdan geçmiş gibi alınabilir.
* ✨ **Piyon Terfisi:** Son yatay sıraya ulaşan piyon **Vezir (`♛`)**, **Kale (`♜`)**, **Fil (`♝`)** veya **At (`♞`)** olarak seçilebilir.

---

## 🔊 Ses Sistemi

* 🎵 Oyun açılışında aynı klasörde veya `audio/`, `sounds/`, `assets/`, `sfx/` altında şu isimleri arar:
  * `move-self.mp3` *(normal hamle / rok)*
  * `capture.mp3` *(taş alma)*
  * `notify.mp3` *(şah / mat / pat)*
* 📂 Tarayıcı yerel dosya erişimini kısıtlarsa **Ses Seç** butonuyla dosyaları tek seferde bağlayabilirsin.
* 🔇 **Ses: AÇIK/KAPALI** butonuyla sesi susturup açabilirsin.

---

## 🛠️ Kontrol Butonları

| Buton | İşlevi |
| :--- | :--- |
| 🔄 **Oto Döndür** | 2 kişilik modda sıra geçince tahtayı çevirir |
| ↩️ **Geri Al** | Son hamleyi geri alır (AI modunda 2 hamle geri sarar) |
| 🔁 **Yeniden** | Maçı sıfırlar |
| 📜 **Kurallar** | Rok, en passant ve terfi özetini açar |
