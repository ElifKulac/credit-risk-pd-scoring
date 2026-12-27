# Kredi Riski Skorlama ve Temerrüt Olasılığı (PD) Tahmini (SQL + Python)

Bu projede, bir bankanın ilişkisel SQL veritabanında tutulan 10.000+ müşteri ve kredi başvuru kaydı üzerinden **SQL** ile veri birleştirme, risk segmentasyonu ve **Python** ile Temerrüt Olasılığı (Probability of Default - PD) skorlama modeli geliştirilmiştir.

## Proje Aşamaları
1. **İlişkisel Veritabanı ve Veri Mühendisliği (`01_kredi_veritabani_uretimi.ipynb` & `02_sql_veri_analizi.ipynb`):**
   - `musteriler` ve `krediler` tablolarının SQL (`INNER JOIN`) ile birleştirilmesi.
   - SQL `CASE WHEN` ve `GROUP BY` sorguları ile kredi skoru segmentlerine göre ön temerrüt oranlarının analizi (`Yüksek Risk: %95.28`, `Orta Risk: %70.02`, `Düşük Risk: %36.12`).
   - Mükerrer başvuruların, mantıksız yaşların ve negatif kredi tutarlarının filtrelenmesi; eksik gelir/skor verilerinin medyan ile doldurulması ve **Borç/Gelir Oranı (DTI)** değişkeninin türetilmesi.
2. **İstatistiksel Modelleme ve Validasyon (`03_kredi_riski_modelleme.ipynb`):**
   - Temizlenen 9.871 kredi başvurusu üzerinde eğitim/test ayrımı (%80 / %20) ve **Lojistik Regresyon** ile müşteri bazlı PD tahmini.

## Model Performans Sonuçları
- **ROC-AUC Skoru:** `0.8116`
- **Gini Katsayısı:** `0.6233`

## Kullanılan Teknolojiler
- SQL (SQLite), Python (Pandas, NumPy, Scikit-learn), Jupyter Notebook

