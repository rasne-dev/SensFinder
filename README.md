# 🎯 SensFinder — CS2 & Valorant

> **Find your ideal mouse sensitivity through real gameplay — not guesswork.**
> Binary search algorithm + 3D aim scenarios + progressive rounds, all in one file.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Site-e8ff47?style=for-the-badge&labelColor=070708&color=e8ff47&logoColor=black)](https://rasne-dev.github.io/SensFinder)
[![License: MIT](https://img.shields.io/badge/License-MIT-555?style=for-the-badge&labelColor=070708)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.3.6-e8ff47?style=for-the-badge&labelColor=070708)](https://github.com/rasne-dev/SensFinder/releases)
[![No Dependencies](https://img.shields.io/badge/Zero%20Dependencies-Single%20File-555?style=for-the-badge&labelColor=070708)]()

---

## 🌐 Live Demo

**[https://rasne-dev.github.io/SensFinder](https://rasne-dev.github.io/SensFinder)**

---

## ✨ How It Works

SensFinder uses a **binary search algorithm** across multiple aim scenarios to converge on the sensitivity you actually perform best at — not just one you think feels right.

### Test Structure & Disciplines

Each round evaluates three core aim disciplines:

| Mode | Discipline | What it tests |
|------|------------|---------------|
| ⚡ **Flick** | Reflex & Target Acquisition | Large, sudden target jumps |
| ⊞ **Gridshot** | Speed & Multi-target Switching | 3 active targets across grid, rapid switching |
| ◎ **Tracking** | Smoothness & Crosshair Placement | Smoothly moving target, cursor on-target time (staying just next to it earns partial credit) |

Each mode tests three phases: **LOW**, **HIGH**, and a **MID (verification)** sensitivity. Performance is weighted (Flick 35%, Gridshot 35%, Tracking 30%).

- **Balanced test order:** LOW/HIGH order alternates per mode with a random start, so warm-up advantage never favors one side.
- **Noise-aware decisions:** Score differences below ~8% are treated as noise instead of forcing the range in a random direction.
- **Overshoot / undershoot analysis:** Every Flick and Gridshot shot — hits *and* misses — is checked: did your first movement fly past the target or stop short? This acts as a second signal next to the score and is shown on the result screen. Near misses are penalized less than shots far off target.
- **All tests combined:** The raw measurements of your last 10 tests (taken on different days and at different times) are combined into one curve; each test's daily form is accounted for separately. The result screen shows this combined result next to the current test, and your next test starts from it. *Clear history* resets it (e.g. after a new mouse).
- **Uncertain results shown as a range:** If confidence is below 25%, the result screen shows the range your modes landed in instead of a single number.
- **Re-test when unclear:** If neither the score nor the movement analysis gives a clear direction, the same LOW/HIGH pair is measured once more and averaged (adds ~20–25 s to that mode).
- **Range expansion:** If your best score keeps landing at the edge of the tested range, the range is widened in that direction — so a starting sens far from your ideal no longer caps the result.
- **Data-based confidence:** Confidence comes from a curve fitted to all your measured scores: it is high only when your performance clearly peaks around the result. If your scores don't depend on sens (just noise), confidence stays low instead of rising with every round.

- **Round 1 (Initial Setup):** 9 phases (3 modes × 3 tests, ~2.3 min) establishing an accurate initial baseline.
- **Round 2+ (Quick Refinement):** 9 phases (3 modes × 3 tests, ~2 min) narrowing down the exact sweet spot.

### Progressive Refinement

```
Round 1  →  Baseline result  (~2.3 min)
Round 2  →  Narrowed range   (~2 min)
Round 3+ →  Refined result   (~2 min)
```

Confidence depends on how clearly your scores respond to sens, not on the round count. A low value after several rounds means the values around your result feel about equally good to you — or, if the result screen says so, that your ideal sens is beyond the tested range and a few more rounds are needed.

Run as many rounds as you want. Each one narrows the range further. Your progress is **saved automatically** — close the tab and resume later.

---

## 🎮 Supported Games

| | CS2 | Valorant |
|---|---|---|
| Yaw constant | 0.022 | 0.07 |
| Default FOV | 90 | 103 |
| Sensitivity range | 0.05 – 10 | 0.01 – 2.0 |
| Theme | Yellow-green | Purple |

Cross-game conversion (plus a Universal Converter modal for **Apex Legends, Overwatch 2, Call of Duty, Rainbow Six Siege, and Fortnite**) and **Scoped / ADS multiplier** recommendations are shown on every result screen.

---

## ✨ Key Features

- **Grip Style Adaptation:** Choose Wrist, Arm, Hybrid, or Unknown to tailor starting ranges, target spread, and discipline weights. The result screen tells you which style's typical cm/360° range your result falls in.
- **A/B Blind Comparison Test:** Directly compare your previous sensitivity against SensFinder's recommendation without seeing which is which.
- **Customizable Free Warmup:** Practice Flick, Gridshot, or Tracking anytime with adjustable target size, speed, count, and duration.
- **Graphics Quality Presets:** Switch between **High** and **Performance (FPS+)** presets for maximum frame rates on lower-end hardware.
- **Customization & Data Portability:** Crosshair builder, hit-sound presets, colorblind-friendly target colors, **PNG result card** export, and **JSON backup/import**.

---

## 🖱️ Calibration

Don't know your current sensitivity? Use the built-in **mousepad calibration**:

1. Click **"Calibrate via 360° movement"**
2. Place your mouse at one edge of your pad
3. Slide to the opposite edge
4. Press **Left Click** to save your estimated sensitivity (or press **ESC** to cancel without overwriting)

---

## ⌨️ Controls

| Key / Action | Effect |
|---|---|
| **Left Click** | Shoot target |
| **Mouse Move** | Aim (pointer lock) |
| **ESC** | Pause / resume |
| **ESC (pause menu)** | End early or quit |

Pausing mid-test saves your progress. "End & Show Results" shows the best estimate from completed phases.

---

## 🔗 Quick Calculator & Link Parameters

- **cm/360° → sens:** type a target cm/360° under the sensitivity field and the sensitivity is calculated for your DPI and game.
- **Remembered settings:** game, DPI and sensitivity (per game) are restored the next time you open the page.
- **Prefill via URL:** `?game=cs2|val&dpi=800&sens=0.4&fov=103` — invalid values are ignored.
  Example: `https://rasne-dev.github.io/SensFinder/?game=val&dpi=1600&sens=0.35`

---

## 💾 Session Persistence

Every round result is saved to `localStorage`. If you close the browser mid-test, the main menu will show a **"Last Session"** banner with your last known best sensitivity and round number. One click resumes.

---

## 📐 Calculations

### eDPI
```
eDPI = DPI × Sensitivity
```

### cm/360°
```
cm/360° = (360 ÷ (yaw × sens)) ÷ DPI × 2.54
```

### Cross-game Conversion
```
Valorant = CS2_Sens × (0.022 ÷ 0.07)   →  × 0.3143
CS2      = VAL_Sens  × (0.07 ÷ 0.022)  →  × 3.182
```

---

## 🚀 Deployment

### GitHub Pages

```bash
git clone https://github.com/rasne-dev/SensFinder.git
cd SensFinder
```

Push your changes, then:
- **Settings → Pages → Source:** `main` branch, `/ (root)`
- Live at: `https://YOUR_USERNAME.github.io/SensFinder`

### Local

```bash
# Just open the file — no build step, no server needed
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

---

## 📁 Structure

```
SensFinder/
├── index.html      # Entire app — HTML, CSS, JS, Three.js scene
├── README.md       # This file
└── LICENSE         # MIT
```

---

## 🛠️ Tech Stack

| | |
|---|---|
| **Three.js r128** | 3D scene, targets, pointer lock |
| **Vanilla JS** | Binary search engine, test loop, i18n |
| **CSS custom properties** | Per-game theming (CS2 / Valorant) |
| **localStorage** | Session persistence |
| **Google Fonts** | DM Mono + Barlow |

Zero build tools. Zero npm. One HTML file.

---

## 🌍 Language
 
Full **Turkish / English** toggle in the UI. Language preference is saved automatically to `localStorage` (defaults to browser locale).

---

## 📜 License

MIT — see [LICENSE](LICENSE)

---

---

# 🇹🇷 Türkçe

## SensFinder Nedir?

SensFinder, mouse hassasiyetini **gerçek nişan senaryoları** üzerinden **binary search algoritması** ile bulan ücretsiz, tek dosyalık bir web uygulamasıdır. Tahmin yok — performansınla öğrenir.

---

## Nasıl Çalışır?

Her tur, üç temel nişan disiplinini arka arkaya test eder:

| Mode | Disiplin | Neyi Test Eder? |
|-----|----------|-----------------|
| ⚡ **Flick** | Refleks & Hedef Yakalama | Ani ve geniş açılı hedef sıçramaları |
| ⊞ **Gridshot** | Hız & Çoklu Hedef Geçişi | Grid üzerinde 3 eşzamanlı aktif hedef, hızlı geçiş |
| ◎ **Tracking** | Pürüzsüzlük & Crosshair Kontrolü | Akıcı hareket eden hedef, crosshair'i hedefte tutma (hedefin hemen yanında kalmak kısmi puan alır) |

Her mod için **DÜŞÜK**, **YÜKSEK** ve **ORTA (doğrulama)** olmak üzere 3 test aşaması uygulanır. Skorlar modun teorik tavanına göre normalize edilir ve ağırlıklandırılır (Flick %35, Gridshot %35, Tracking %30).

- **Hedefi geçme / kısa kalma analizi:** Flick ve Gridshot'taki her atış — isabetler *ve* ıskalar — incelenir: ilk hamlen hedefi geçti mi, yoksa hedefe varmadan mı durdu? Bu, skorun yanında ikinci bir sinyal olarak kullanılır ve sonuç ekranında gösterilir. Kıl payı ıskalar, hedeften uzak atışlardan daha az ceza alır.
- **Tüm testlerin birleşimi:** Son 10 testinin (farklı gün ve saatlerde yapılan) ham ölçümleri tek bir eğride birleştirilir; her testin günlük formu ayrı hesaba katılır. Sonuç ekranı bu birleşik sonucu mevcut testin yanında gösterir ve sonraki test buradan başlar. *Geçmişi temizle* bunu sıfırlar (ör. yeni fare aldığında).
- **Belirsiz sonuç aralık olarak:** Güven %25'in altındaysa sonuç ekranı tek sayı yerine modların bulduğu aralığı gösterir.
- **Kararsızsa tekrar ölçüm:** Ne skor ne de hamle analizi net bir yön vermezse aynı DÜŞÜK/YÜKSEK çifti bir kez daha ölçülür ve ortalaması alınır (o moda ~20–25 sn ekler).
- **Aralık genişletme:** En iyi skorun test edilen aralığın ucunda kalırsa aralık o yöne genişletilir; ideal sensinden uzak bir başlangıç değeri sonucu artık sınırlamaz.
- **Veriye dayalı güven:** Güven, tüm ölçülen skorlarına oturtulan eğriden hesaplanır: yalnızca performansın sonucun çevresinde belirgin bir tepe yapıyorsa yüksek çıkar. Skorların sense bağlı değilse (yalnızca gürültü) güven her turda kendiliğinden artmaz, düşük kalır.

- **1. Tur (İlk Kurulum):** 9 aşama (3 mod × 3 test, ~2.3 dk) ile hızlı ve doğru bir temel aralık oluşturur.
- **2+ Tur (Hızlı İnce Ayar):** 9 aşama (3 mod × 3 test, ~2 dk) ile hassasiyeti tam noktasına oturtur.

### Aşamalı İyileştirme

```
Tur 1   →  Temel sonuç     (~2.3 dk)
Tur 2   →  Daraltılmış     (~2 dk)
Tur 3+  →  İnce ayarlı     (~2 dk)
```

Güven tur sayısına değil, skorlarının sense ne kadar net tepki verdiğine bağlıdır. Birkaç turdan sonra düşük kalıyorsa sonucun çevresindeki değerler senin için yaklaşık aynıdır — ya da sonuç ekranı belirtiyorsa ideal sensin test edilen aralığın dışındadır ve birkaç tur daha gerekir.

Her tur aralığı daha da daraltır. İlerlemeniz **otomatik olarak kaydedilir** — sekmeyi kapatıp dilediğinizde devam edebilirsiniz.

---

## Kontroller

| Tuş / Eylem | İşlev |
|---|---|
| **Sol Tık** | Hedefe ateş et |
| **Fare Hareketi** | Nişan al (pointer lock) |
| **ESC** | Duraklat / devam et |
| **ESC (pause menüsü)** | Erken bitir veya çık |

---

## Hızlı Hesaplayıcı & Bağlantı Parametreleri

- **cm/360° → sens:** Hassasiyet alanının altına hedef cm/360° değerini yaz; DPI ve oyuna göre hassasiyet hesaplanır.
- **Hatırlanan ayarlar:** Oyun, DPI ve (oyun başına) hassasiyet bir sonraki açılışta geri yüklenir.
- **URL ile ön-doldurma:** `?game=cs2|val&dpi=800&sens=0.4&fov=103` — geçersiz değerler yok sayılır.
  Örnek: `https://rasne-dev.github.io/SensFinder/?game=val&dpi=1600&sens=0.35`

---

## Oturum Kaydı

Her tur sonunda ilerleme `localStorage`'a kaydedilir. Tarayıcıyı kapatıp açarsan ana menüde **"Son Oturum"** banner'ı çıkar — tek tıkla kaldığın yerden devam edersin.

---

## Kalibrasyon

Mevcut hassasiyetini bilmiyorsan:
1. **"360° mousepad hareketi ile kalibre et"** butonuna tıkla
2. Fareyi pad'in bir kenarına koy, karşı kenara sürükle
3. **Sol Tık** ile hesaplanan hassasiyeti kaydet (mevcut ayarını değiştirmeden iptal etmek için **ESC**'ye bas)

---

## Öne Çıkan Özellikler

- **Tutuş Stili Uyumu:** Bilek, Kol, Hibrit veya Bilmiyorum profilleriyle test ağırlıklarını ve hedef yayılımını özelleştir. Sonuç ekranı, bulduğun cm/360° değerinin hangi stilin tipik aralığında olduğunu söyler.
- **Dürbün (ADS / Scoped) & Çoklu Oyun Dönüştürücü:** Sonuç ekranında CS2/Valorant dürbün çarpanı önerileri ile Apex, OW2, CoD, R6 ve Fortnite karşılıklarını tek tıkla kopyala.
- **A/B Kör Karşılaştırma & Serbest Isınma:** Eski ve yeni hassasiyeti gizli A/B testiyle kıyasla ya da hedef boyutu, hızı ve süresi ayarlanabilir serbest ısınma modlarını kullan.
- **Grafik Performans Önayarları:** Tercihler bölümünden **Yüksek** veya **Performans (FPS+)** modunu seçerek düşük donanımda akıcı FPS elde et.
- **Görsel Kart & Yedekleme:** Sonuçlarını **PNG görsel kart** olarak indir ve tüm geçmiş/tercihlerini **JSON** ile yedekle.

---

## GitHub Pages'e Yükleme

```bash
git clone https://github.com/rasne-dev/SensFinder.git
cd SensFinder
```

Değişikliklerini push'ladıktan sonra:
- **Settings → Pages → Source:** `main` branch, `/ (root)`
- Adresin: `https://KULLANICI_ADIN.github.io/SensFinder`

### Yerel Kullanım

`index.html` dosyasını doğrudan tarayıcıda aç. Kurulum gerekmez.

---

## Lisans

MIT — bkz. [LICENSE](LICENSE)