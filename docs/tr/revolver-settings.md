# Revolver Parametre Ayarları

**Service → Parameters → 03 Screwing Station** bölümünden erişilir.

<img src="../_media/3-RevolverSettings.png" width="700" alt="Revolver Settings">

## Zamanlama Parametreleri

| Parametre | Değer | Açıklama |
|---|---|---|
| Screwing heads safe distance (mm) | 285 | Vidalama kafasının güvenli mesafesi |
| Screw signal time (ms) | 1000 | Vida sinyali bekleme süresi |
| Screw came time (ms) | 3000 | Vidanın geldiğinin doğrulanma süresi |
| Revolver set-reset time (ms) | 1000 | Revolverin set/reset süresi |
| Jaw setting up time (ms) | 3000 | Çene kurulum süresi |
| Screwing tool set time (ms) | 100 | Vidalama aleti kurulum süresi |
| Vertical clamp set time (ms) | 100 | Dikey mengene kurulum süresi |
| Horizontal clamp set time (ms) | 2000 | Yatay mengene kurulum süresi |

## Pozisyon Parametreleri

| Parametre | Değer | Açıklama |
|---|---|---|
| Distance from screwing A to fixed (mm) | 115 | Vida noktası A'dan sabit noktaya mesafe |
| A level set position (mm) | -20 | A seviyesi referans pozisyonu |
| Gripper velocity before first screw (mm/s) | 200 | İlk vidadan önce gripper hızı |
| Horizontal clamp position (mm) | 2000 | Yatay mengene pozisyonu |
| Profile Table - Sensor Distance (mm) | 140 | Profil tablası sensör mesafesi |

## Revolver Pozisyon Tablosu

Revolver pozisyonları, vidanın profil üzerinde atılacağı **yatay konumu** (Y ekseni) belirler. Work Page'deki **Screw Y Position** değeriyle eşleşen Revolver, makine tarafından otomatik olarak seçilir. 8 farklı pozisyon tanımlanabilir.

| Revolver | Pozisyon (mm) |
|---|---|
| Revolver 1 | 10 |
| Revolver 2 | 20 |
| Revolver 3 | 30 |
| Revolver 4 | 35 |
| Revolver 5 | 39 |
| Revolver 6 | 40 |
| Revolver 7 | 41 |
| Revolver 8 | 43 |

> **Not:** Parametreler değiştirildikten sonra **Save Params** butonuna basılmalıdır. **Load Fact. Def.** butonu tüm parametreleri fabrika varsayılanlarına sıfırlar.
