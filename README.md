# Tablo Verisinde Makine Öğrenmesi

Laptop fiyat regresyonu, Titanic hayatta kalma sınıflandırması ve ülke göstergeleriyle KMeans kümelemesini bir araya getiren üç makine öğrenmesi projesi. Her çalışma veri hazırlama, model karşılaştırma ve sonuç yorumlama adımlarını uçtan uca uygular.

## Projeler

### Laptop fiyat tahmini

[laptop-fiyat-tahmini.ipynb](laptop-fiyat-tahmini.ipynb) içinde sayısal ve kategorik özellikler işlenip regresyon modelleri aynı test düzeniyle karşılaştırılır. En yüksek test performansını `R² ≈ 0,838` ile XGBoost alır. CatBoost `0,836`, Gradient Boosting `0,831` ve Random Forest `0,821` değerleriyle onu izler.

### Askeri güç göstergeleriyle ülke kümeleri

[askeri-guc-kumeleme.ipynb](askeri-guc-kumeleme.ipynb) ülkeleri askeri güç göstergelerine göre gruplar. Ülke adı sütununun tekrarı olan alanlar temizlenir, 138 ülke ve 38 sayısal gösterge standartlaştırılır. Küme sayısı WCSS ve silhouette eğrileriyle incelenir. Dört kümeli nihai çözümde silhouette skoru `0,446` olur ve ülkelerin büyük bölümü 103 üyeli ana kümede toplanır.

### Titanic hayatta kalma tahmini

[titanic-hayatta-kalma.ipynb](titanic-hayatta-kalma.ipynb) içinde eksik değerler ve kategorik değişkenler işlenerek sınıflandırma modelleri karşılaştırılır. `GradientBoostingClassifier` yaklaşık `%83,8` doğrulukla ilk sırada yer alır. Random Forest `%82,1`, AdaBoost `%81,6` ve Logistic Regression `%80,4` seviyesindedir.

## Dosyalar

| Dosya | Açıklama |
| --- | --- |
| [laptop-fiyat-tahmini.ipynb](laptop-fiyat-tahmini.ipynb) | Laptop fiyatı regresyonu ve model karşılaştırması |
| [askeri-guc-kumeleme.ipynb](askeri-guc-kumeleme.ipynb) | Ülke göstergeleriyle KMeans kümelemesi ve küme sayısı değerlendirmesi |
| [titanic-hayatta-kalma.ipynb](titanic-hayatta-kalma.ipynb) | Titanic hayatta kalma tahmini ve sınıflandırıcı karşılaştırması |

## Veri Seti

Notebooklar aşağıdaki veri dosyalarını depo kökünden okur. Veri setleri depoya eklenmedi.

| Beklenen dosya | Kullanıldığı notebook |
| --- | --- |
| `laptop_data.csv` | Laptop fiyat tahmini |
| `World-military-power.xlsx` | Askeri güç göstergeleriyle ülke kümeleri |
| `ttrain.csv`, `ttest.csv` | Titanic hayatta kalma tahmini |

## Kurulum ve Çalıştırma

```powershell
python -m pip install pandas numpy scikit-learn xgboost catboost openpyxl matplotlib seaborn yellowbrick jupyter
jupyter notebook
```
