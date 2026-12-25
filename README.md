# GeoAI with Python Dataset

Data pendamping buku **GeoAI dengan Python: Panduan Praktis AI Geospasial untuk Pertanian Presisi** karya Sudianto dan Rizal Wahyu Pratama.

*Companion data for the Indonesian book "GeoAI dengan Python" by Sudianto and Rizal Wahyu Pratama. Free to use with credit to both authors (CC BY 4.0).*

## Isi

| Berkas | Keterangan |
|---|---|
| `orbitani_npk.csv` | 926 bacaan sensor tanah Orbistick dari platform [Orbitani](https://www.orbitani.com), dipakai di BAB 14 |

Data direkam pada 29 Juli sampai 11 Desember 2026 dengan tiga alat, sebagian besar di sekitar Purwokerto, Jawa Tengah.

## Kolom data

| Kolom | Arti | Satuan |
|---|---|---|
| `device` | Kode alat | |
| `time` | Waktu bacaan | WIB (UTC+7) |
| `spot` | Nomor titik pengukuran untuk setiap alat | |
| `lat`, `lon` | Lintang dan bujur, dibulatkan sampai sekitar 1 km | derajat |
| `nitrogen`, `phosphorus`, `potassium` | Bacaan N, P, dan K dari sensor | mg/kg |
| `ph` | pH tanah | |
| `ec` | Daya hantar listrik tanah | µS/cm |
| `moisture` | Kelembapan tanah | % |
| `temperature` | Suhu tanah | °C |
| `rainfall` | Curah hujan bulanan di lokasi, dari Orbitani | mm |
| `n_cal`, `p_cal`, `k_cal` | N, P, dan K setelah dikalikan faktor kalibrasi Orbitani, untuk model rekomendasi tanaman | |
| `crop` | Rekomendasi tanaman dari Orbitani | |

Sel kosong berarti nilainya tidak tersedia pada bacaan tersebut.

## Cara menggunakan

```python
import pandas as pd

URL = ("https://raw.githubusercontent.com/rizaledc/"
       "GeoAI-with-Python-Dataset/main/orbitani_npk.csv")
sensor = pd.read_csv(URL, parse_dates=["time"])
print(sensor.shape)          # (926, 17)
```

Data ini adalah bacaan lapangan yang belum disaring. Sebelum dianalisis:

1. Keluarkan bacaan dengan EC di atas 2.000 µS/cm karena berada di luar kisaran lazim.
2. Keluarkan bacaan pada 30 detik pertama setelah alat ditancapkan, karena sensor belum stabil.
3. Kelompokkan bacaan yang berurutan menjadi sesi. Banyak bacaan berasal dari satu kali penancapan, jadi jangan diperlakukan sebagai sampel yang terpisah.
4. Saat menguji model, pisahkan data latih dan data uji menurut kunjungan, bukan secara acak.

## Batasan

- **Belum ada uji laboratorium.** Nilai N, P, dan K adalah bacaan sensor. Gunakan untuk membandingkan titik, bukan sebagai kadar hara sebenarnya.
- **Tidak untuk menentukan dosis pupuk secara langsung.** Periksa dahulu dengan uji tanah atau penyuluh setempat.
- **Lokasi hanya kira-kira.** Koordinatnya tidak cukup teliti untuk dicocokkan dengan satu petak atau satu piksel citra satelit beresolusi tinggi.

## Etika penggunaan

Kami meminta setiap pengguna untuk:

- tidak mencoba mencari atau mengungkap letak persis lahan maupun pemiliknya;
- menyebutkan batasan di atas ketika menyajikan hasil dari data ini;
- menjelaskan perubahan yang dilakukan pada data;
- tidak memberi kesan bahwa penulis atau Orbitani mendukung produk atau kesimpulan Anda.

## Lisensi dan cara menyebut sumber

Data ini berlisensi [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Silakan digunakan, dibagikan, dan diolah untuk keperluan apa pun, **asalkan menyebut Sudianto dan Rizal Wahyu Pratama**.

Contoh penulisan:

> Sudianto dan R. W. Pratama, "GeoAI with Python Dataset," 2026. [Online]. Tersedia: https://github.com/rizaledc/GeoAI-with-Python-Dataset

```bibtex
@misc{sudianto2026geoai,
  author = {Sudianto and Pratama, Rizal Wahyu},
  title  = {GeoAI with Python Dataset},
  year   = {2026},
  url    = {https://github.com/rizaledc/GeoAI-with-Python-Dataset}
}
```

## Pertanyaan

Jika menemukan kesalahan pada data, sampaikan melalui tab **Issues** di repositori ini.
