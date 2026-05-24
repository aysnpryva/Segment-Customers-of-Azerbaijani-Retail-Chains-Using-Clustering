#  Customer Segmentation — Azerbaijani Retail Chains

> Unsupervised learning pipeline to segment customers of local retail chains (e.g. Bravo, Araz) using RFM analysis and KMeans clustering.

---

## ⚠️ Dataset Haqqında Qeyd

Bu layihədə **proxy dataset** istifadə edilmişdir. Real Bravo/Araz müştəri datası açıq mənbədə əlçatan olmadığı üçün, eyni biznes məntiqini əks etdirən [Kaggle E-Commerce Behavior Dataset](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store) istifadə edilmişdir. Metodologiya və seqmentasiya məntiqi real Azərbaycan pərakəndə zəncirlərinə birbaşa tətbiq oluna bilər.

---

## 📌 Layihə Haqqında

Bu layihə **RFM (Recency, Frequency, Monetary)** scoring və **KMeans clustering** tətbiq edərək müştəriləri davranışlarına görə seqmentlərə bölür. Məqsəd Azərbaycan pərakəndə zəncirlərinin marketinq strategiyalarını optimallaşdırmasına kömək etməkdir.

---

## 🎯 Məqsədlər

- Müştəriləri alış davranışına görə unsupervised learning ilə seqmentləşdirmək
- End-to-end pipeline qurmaq: data → təmizləmə → RFM → clustering → vizuallaşdırma
- Hər müştəri seqmenti üçün əməli marketinq tövsiyələri vermək

---

## 📂 Dataset

**Mənbə:** [E-Commerce Behavior Data from Multi-Category Store](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)

| Fayl | Sətir sayı | Təsvir |
|------|-----------|--------|
| 2019-Oct.csv | 42,448,764 | Oktyabr 2019 hadisələri |
| 2019-Nov.csv | 67,501,979 | Noyabr 2019 hadisələri |

**İstifadə edilən sütunlar:**

| Sütun | Təsvir |
|-------|--------|
| `event_time` | Hadisənin vaxtı |
| `event_type` | view / cart / purchase |
| `user_id` | Unikal müştəri ID |
| `price` | Məhsulun qiyməti |

---

## 🔬 Metodologiya

### 1. Data Preprocessing
- Oktyabr və Noyabr datasetləri birləşdirildi (109M+ sətir)
- Yalnız `purchase` hadisələri saxlandı → 1,659,788 sətir
- `event_time` datetime formatına çevrildi
- Yalnız RFM üçün lazımlı sütunlar saxlandı: `event_time`, `user_id`, `price`

### 2. RFM Analizi
Hər müştəri üçün 3 metrik hesablandı:

| Metrik | Təsvir | Formula |
|--------|--------|---------|
| **R** — Recency | Son alışdan neçə gün keçib? | `reference_date - son_alis_tarixi` |
| **F** — Frequency | Alış sayı | `count(purchases)` |
| **M** — Monetary | Ümumi xərc | `sum(price)` |

### 3. Outlier — Clipping (Silmə Yox!)
- **99-cu persentillə limitləmə** tətbiq edildi
- VIP müştərilər (yüksək xərcləyənlər) analizdən **çıxarılmadı**
- Ekstremal dəyərlər yalnız limitləndi:
```
Frequency max → 17 dəfə  (640 əvəzinə)
Monetary max  → 7,334$   (344,153$ əvəzinə)
697,470 müştərinin hamısı saxlandı ✅
```

### 4. Log Transformasiya
- `np.log1p()` tətbiq edildi — dəyərlərin paylanmasını normallaşdırdı
- KMeans-in düzgün işləməsi üçün vacibdir

### 5. Feature Scaling
- **StandardScaler** ilə normallaşdırma
- Bütün sütunlar: ortalama=0, std=1

### 6. KMeans Clustering
- **Elbow Method** + **Silhouette Score** ilə optimal K tapıldı
- **K=4** seçildi — ətraflı izahat üçün `note.md`-ə bax

---

## 📊 Nəticələr

| Seqment | Say | Recency | Frequency | Monetary | Təsvir |
|---------|-----|---------|-----------|----------|--------|
| 🔴 Dormant Customers | 280,157 | 33 gün | 1.1x | $119 | Uzun müddətdir almayıb |
| 🔵 Loyal Customers | 237,372 | 29 gün | 1.9x | $717 | Müntəzəm alıcılar |
| 🟢 New Customers | 98,427 | 5 gün | 1.6x | $332 | Yenicə qazanılıb |
| 💛 VIP Customers | 81,514 | 15 gün | 7.7x | $2,629 | Ən dəyərli müştərilər |

---

## 💡 Marketinq Tövsiyələri

| Seqment | Strategiya |
|---------|-----------|
| 🔴 Dormant | "Sizi itirdik" emaili, son şans kampaniyası |
| 🔵 Loyal | Loyalty kartı, xal sistemi, üzv təklifləri |
| 🟢 New | Xoş gəldin endirimi, ikinci alışa 10% endirim |
| 💛 VIP | Ekskluziv təkliflər, erkən giriş, VIP xidmət |

---

## 🛠️ Tech Stack

| Kitabxana | Məqsəd |
|-----------|--------|
| `pandas` | Data yükləmə və manipulyasiya |
| `numpy` | Log transformasiya, riyazi əməliyyatlar |
| `scikit-learn` | KMeans, StandardScaler, Silhouette Score |
| `matplotlib` | Vizuallaşdırma |
| `seaborn` | Statistik qrafiklər |



## 🚀 Necə İşlətmək Olar

1. [Kaggle](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)-dən dataseti yüklə
2. `notebook.ipynb`-i Kaggle və ya Jupyter-də aç
3. Bütün cell-ləri sırayla işlət
