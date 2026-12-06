
# Deliverable 4 — Model Results & Validity Tests

## Research Project

Data Science for Economics and Business
Master of Applied Economics
Universitas Padjadjaran

Author: Aning Taurina Aswan
Student ID: 120720260026

## Research Question

Apakah realisasi belanja modal APBD per kapita berkaitan dengan PDRB sektor konstruksi kabupaten/kota di Jawa Barat selama 2020–2024, setelah memperhitungkan ukuran ekonomi daerah?

## Dataset

- Source: Deliverable 2 Clean Dataset
- Original sources: BPS and DJPK
- Observations: 135
- Regions: 27
- Period: 2020–2024
- Balanced panel
- SHA-256: 49b6db59e299c05c44e4aa8a1b13e4dac9485308931d998df74ab289125e3250

## Main Model

- Two-Way Fixed Effect Model
- Entity Fixed Effects
- Year Fixed Effects
- Entity-clustered standard errors
- G-1 degrees-of-freedom correction

## Main Results

- Coefficient X: -0.002617
- Corrected P-value X: 0.832850
- R-squared: 0.226513
- Joint F-statistic: 5.093640
- Joint P-value: 0.013596

## Sensitivity Analysis

- Full sample: 135
- Sensitivity sample: 120
- Leave-One-Region-Out: 27 estimations

## Reproducibility Instructions

1. Open the Deliverable 4 notebook in Google Colab.
2. Use the documented Python package versions.
3. Upload Clean_Dataset_Jawa_Barat_2020_2024.xlsx.
4. Restart the runtime and run all cells.
5. Verify dataset SHA-256 consistency.
6. Compare notebook outputs with the final report.

## Interpretation

The results represent conditional statistical
associations and should not be interpreted as
causal effects.

## Research Conclusion

Penelitian ini menganalisis hubungan antara realisasi belanja modal APBD per kapita dan PDRB sektor konstruksi pada 27 kabupaten/kota di Jawa Barat selama periode 2020–2024, menggunakan 135 observasi data panel.

Berdasarkan hasil pemilihan model, Two-Way Fixed Effect Model digunakan sebagai model utama dengan entity-clustered standard errors dan koreksi derajat kebebasan G-1.

Koefisien belanja modal per kapita sebesar -0.002617 dengan p-value 0.832850. Interval kepercayaan 95% berada pada rentang -0.027850 hingga 0.022616.

Belum terdapat bukti statistik yang cukup untuk menyimpulkan adanya hubungan linear kondisional antara realisasi belanja modal APBD per kapita dan PDRB sektor konstruksi kabupaten/kota di Jawa Barat selama 2020–2024, setelah memperhitungkan PDRB nonkonstruksi serta efek wilayah dan tahun.

Pengujian simultan menghasilkan F-statistic sebesar 5.093640 dengan p-value 0.013596. R-squared model sebesar 0.226513.

Pada sensitivity sample, koefisien X sebesar -0.002062 dengan p-value 0.878858.

Sebanyak 27 dari 27 estimasi Leave-One-Region-Out menghasilkan koefisien X yang tidak signifikan secara statistik.

Hasil penelitian menunjukkan bahwa keputusan hipotesis utama konsisten terhadap pemeriksaan sensitivitas yang dilakukan.

Namun, hasil tersebut tidak membuktikan bahwa belanja modal tidak memiliki manfaat ekonomi maupun dampak terhadap pembangunan. Interpretasi tetap dibatasi oleh spesifikasi model, karakteristik data, periode penelitian, dan kemungkinan endogenitas.
