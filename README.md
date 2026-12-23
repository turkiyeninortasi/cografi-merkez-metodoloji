# Coğrafi Merkez Hesaplama Metodolojisi

> **Alan Ağırlıklı Sentroid (AWC) yöntemiyle ülke ve il coğrafi merkezlerinin hesaplanması — akademik açıklama.**

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-green.svg)](LICENSE)

---

## Yöntem: Alan Ağırlıklı Sentroid (AWC)

### Tanım

Coğrafi merkezin hesaplanmasında kullanılan **Alan Ağırlıklı Sentroid** algoritması,
bir poligonun (ülke veya il sınırı) geometrik merkezini, her alt bölgenin alanıyla
orantılı ağırlık vererek hesaplar.

### Matematiksel Formül

Shoelace (Gauss Alan) formülüne dayalı:

```
Alan = Σ (xᵢ × yᵢ₊₁ - xᵢ₊₁ × yᵢ) / 2

Merkez_x = Σ [(xᵢ + xᵢ₊₁) × (xᵢ × yᵢ₊₁ - xᵢ₊₁ × yᵢ)] / (6 × Alan)
Merkez_y = Σ [(yᵢ + yᵢ₊₁) × (xᵢ × yᵢ₊₁ - xᵢ₊₁ × yᵢ)] / (6 × Alan)
```

### Neden AWC?

| Yöntem | Avantaj | Dezavantaj |
|---|---|---|
| **Alan Ağırlıklı Sentroid** | Poligon şekline duyarlı, adalı/çok parçalı ülkelerde doğru | Dışbükey olmayan şekillerde sınır dışına çıkabilir |
| Görsel Merkez | Her zaman poligon içinde | Hesaplama karmaşık |
| Basit Ortalama | Hızlı | Ada gruplarında yanlış |

### Çok Parçalı Poligonlar (MultiPolygon)

Türkiye ve çoğu ülke birden fazla poligon içerir (adalar, enklav bölgeler).
Çözüm: Her poligonun alanı hesaplanır ve toplam alana oranı ağırlık olarak kullanılır:

```
Toplam_Merkez = Σ (Poligon_Alanı × Poligon_Merkezi) / Toplam_Alan
```

---

## Veri Kaynakları

| Kaynak | Versiyon | Kullanım |
|---|---|---|
| GADM | 4.1 | İl ve ülke sınırları |
| Natural Earth | 10m | Ülke sınırları (alternatif) |
| OpenStreetMap | 2024 | Doğrulama |

---

## Türkiye Sonuçları

| Parametre | Değer |
|---|---|
| Enlem | 39.245472°N |
| Boylam | 35.487361°E |
| Konum | Eşrefpaşa, Yozgat |
| Analiz Edilen Nokta | 847.293 |
| Sınır Uzunluğu | 9.648 km |

---

## Kaynakça

- Sinnott, R.W. (1984). Virtues of the Haversine. *Sky and Telescope*, 68(2), 159.
- Brodzik, M.J. & Knowles, K.W. (2002). EASE-Grid: A Versatile Set of Equal-Area Projections. *Discrete Global Grids*.
- GADM (2023). Database of Global Administrative Areas, Version 4.1.

---

## İlgili Projeler

- [Türkiye'nin Ortası](https://turkiyeninortasi.github.io)
- [Türkiye İl Merkezleri](https://turkiyeninortasi.github.io/turkiye-il-merkezleri/)
- [Middle of Countries](https://middleofcountries.github.io)

## Lisans

MIT Lisansı
