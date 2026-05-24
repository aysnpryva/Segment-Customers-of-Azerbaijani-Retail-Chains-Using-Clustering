# 📝 Texniki Qərarlar və Biznes İzahatı

## 0. Dataset Haqqında Qeyd

Bu layihə **"Azerbaijani Retail Chains"** adlanır, lakin real Bravo/Araz müştəri datası açıq mənbədə mövcud deyil. Ona görə eyni biznes məntiqini əks etdirən Kaggle E-Commerce datası **proxy** kimi istifadə edilmişdir. Metodologiya real Azərbaycan datasetinə dəyişiklik olmadan tətbiq oluna bilər.

---

## 1. Niyə K=4 Seçdik?

### Elbow Method Nəticələri:
```
K=2  → inertia: 1,318,664
K=3  → inertia: 1,000,821
K=4  → inertia:   795,018  ← dirsək burada
K=5  → inertia:   683,337
K=6  → inertia:   583,802
...
```

### Silhouette Score Nəticələri:
```
K=2  → 0.3917  (ən yüksək, amma çox sadə)
K=3  → 0.3011
K=4  → 0.3043  ← seçdik
K=5  → 0.2788  (ən aşağı ❌)
K=6  → 0.2935
...
```

### Niyə K=2 seçmədik?
Silhouette Score-a görə K=2 riyazi ən yaxşıdır. Lakin:
```
K=2 → yalnız 2 qrup:
      "aktiv müştərilər" və "passiv müştərilər"
      Bu marketinq üçün çox sadədir ❌
      Fərqli strategiya qurmaq olmur
```

### Niyə K=4 seçdik?
```
Elbow    → K=4 dirsək nöqtəsidir ✅
Silhouette → K=2-dən sonra K=4 ən yüksəkdir (0.3043) ✅
Biznes   → 4 seqment marketinq üçün əməlidir ✅

4 fərqli seqment = 4 fərqli strategiya:
💛 VIP Customers
🔵 Loyal Customers
🟢 New Customers
🔴 Dormant Customers
```

---

## 2. Niyə RFM İstifadə Etdik?

RFM müştəri davranışını 3 sadə rəqəmlə ifadə edir:

| Metrik | Sual | Niyə Vacibdir |
|--------|------|---------------|
| **R** — Recency | Son alışdan neçə gün keçib? | Teze alan müştəri daha aktiv deməkdir |
| **F** — Frequency | Neçə dəfə alıb? | Tez-tez alan müştəri loyaldır |
| **M** — Monetary | Cəmi nə qədər xərcləyib? | Çox xərcləyən müştəri daha dəyərlidir |

---

## 3. Outlier — Niyə Clipping, Silmə Yox?

İlk versiyada IQR metodu ilə 122,308 müştəri silinmişdi. Bu **səhv** idi, çünki:

```
Silinənlər arasında:
Frequency max → 640 dəfə alış  → VIP və ya loyal müştəri
Monetary max  → 344,153$       → ən dəyərli müştəri!

Bu müştəriləri silmək → ən dəyərli seqmenti itirmək deməkdir ❌
```

**Düzgün yol — 99-cu persentillə Clipping:**
```
Monetary 99-cu persentil = 7,334$
344,153$ xərcləyən → 7,334$-a limitlənir
Silinmir, analizdə qalır ✅

Nəticə:
Əvvəl → 575,162 müştəri (122K silindi)
İndi  → 697,470 müştəri (heç kim silinmədi) ✅
```

---

## 4. Niyə Log Transformasiya?

RFM dəyərləri sağa əyilmiş (skewed) paylanmaya malikdir:
```
Monetary əvvəl:  0.77$  →  7,334$  (böyük fərq, əyilmiş)
Monetary sonra:  0.57   →  8.90    (kiçik, normal paylanma ✅)
```

`np.log1p()` istifadə etdik — `log(1 + x)` — çünki:
```
Sıfır dəyər olsa belə işləyir (log(0) = -∞ problem yaradır)
log1p(0) = log(1) = 0 ✅
```

KMeans məsafəyə əsaslanır — əyilmiş data klasterləri korlayır. Log transformasiya bunu həll edir.

---

## 5. Niyə StandardScaler?

Log transformasiyadan sonra belə fərqlər var idi:
```
Recency   → 0.69  →  4.11
Frequency → 0.69  →  2.89
Monetary  → 0.57  →  8.90  ← hələ də böyük
```

StandardScaler hər sütunu eyni ölçüyə gətirdi:
```
Hamısı → ortalama=0, std=1
KMeans hamısına bərabər əhəmiyyət verir ✅
```

---

## 6. DBSCAN Haqqında

DBSCAN sınandı, lakin 697,470 nöqtə üçün Kaggle-ın RAM limiti aşıldı:
```
DBSCAN → hər nöqtəni digər bütün nöqtələrlə müqayisə edir
         697,470 × 697,470 = 486 milyard müqayisə → RAM bitdi 💥

KMeans → hər nöqtəni yalnız K=4 mərkəzlə müqayisə edir
         697,470 × 4 = 2.8 milyon müqayisə → sürətli ✅
```

Bu real data science problemidir. Həll yolları:
- HDBSCAN (daha səmərəli alternativ)
- Güclü server (çox RAM)
- 50,000 nöqtəlik nümunə üzərində işlətmək

**Nəticə:** Bu dataset üçün KMeans həm texniki, həm biznes baxımından daha uyğundur.

---

## 7. Seqmentlərin Biznes Mənası

### 💛 VIP Customers (81,514 nəfər — 11.7%)
```
Recency:    15 gün  (bu yaxında alıb ✅)
Frequency:  7.7 dəfə(çox tez-tez alır ✅)
Monetary: 2,629$    (ən çox xərcləyir 💰)
```
**Strategiya:** Ekskluziv təkliflər, erkən giriş, şəxsi menecer, VIP xidmət

---

### 🔵 Loyal Customers (237,372 nəfər — 34.0%)
```
Recency:   29 gün  (orta)
Frequency:  1.9 dəfə
Monetary: 717$     (yaxşı xərcləyir)
```
**Strategiya:** Loyalty kartı, xal sistemi, ekskluziv üzv təklifləri

---

### 🟢 New Customers (98,427 nəfər — 14.1%)
```
Recency:    5 gün  (yenicə alıb ✅)
Frequency:  1.6 dəfə
Monetary: 332$     (orta xərcləyir)
```
**Strategiya:** Xoş gəldin endirimi, ikinci alışa 10% endirim, email kampaniyası

---

### 🔴 Dormant Customers (280,157 nəfər — 40.2%)
```
Recency:   33 gün  (uzun müddətdir almayıb ❌)
Frequency:  1.1 dəfə
Monetary: 119$     (az xərcləyib)
```
**Strategiya:** "Sizi itirdik" emaili, son şans kampaniyası, böyük endirim kodu

---

## 8. Əsas Tapıntılar

- 109 milyon hadisədən yalnız **1.51%-i** real alışdır — bu normal e-commerce göstəricisidir
- Müştərilərin **40.2%-i** yatmışdır — təcili qaytarma kampaniyası lazımdır
- **VIP müştərilər** cəmi 11.7%-dir, lakin ortalama **2,629$** xərcləyirlər
- **Yeni müştərilər** (14.1%) — çox tezliklə ikinci alışa sövq edilməlidir, əks halda yatmış seqmentə keçəcəklər
