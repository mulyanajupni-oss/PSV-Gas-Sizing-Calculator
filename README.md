# Kalkulator Sizing Pressure Safety Valve (PSV) untuk Fluida Gas

Notebook [psv_gas_calculator.ipynb](psv_gas_calculator.ipynb) menghitung luas orifice yang dibutuhkan, memilih ukuran orifice dari tabel VBA, dan menghitung kapasitas pelepasan `Wr`. Notebook ini mengadaptasi prosedur `CB_Cal_Click` dari workbook `PSV Gas.xlsm` untuk perhitungan gas atau uap fase tunggal.

> **Penggunaan untuk desain.** Notebook mempertahankan rumus VBA untuk membantu penelusuran dan pengecekan hasil. Verifikasi metode, basis satuan, dan data valve sebelum memakai hasil untuk desain. Lihat [catatan rumus subkritis](#catatan-rumus-subkritis).

## Cara menjalankan

Gunakan Python 3.10 atau lebih baru dengan Jupyter. Fungsi perhitungan memakai pustaka standar Python. Notebook dapat dijalankan tanpa menginstal Excel atau mengaktifkan makro.

1. Unduh notebook dari repositori.
2. Buka di JupyterLab, Jupyter Notebook, atau Google Colab.
3. Jalankan semua sel dari atas ke bawah untuk melihat contoh awal.
4. Ubah nilai pada sel **Input**, lalu jalankan ulang sel **Input** dan **Hasil**. Gunakan titik desimal dalam kode Python, misalnya `0.975`. Masukkan overpressure 10% sebagai `10.0`.

Jika Jupyter belum terinstal, jalankan perintah berikut dari folder yang berisi notebook.

```bash
python -m pip install jupyterlab
jupyter lab
```

GitHub menampilkan pratinjau statis. Jalankan notebook di salah satu lingkungan di atas untuk menghitung ulang hasil. [Panduan instalasi Jupyter](https://jupyter.org/install) · [Dokumentasi notebook di GitHub](https://docs.github.com/en/repositories/working-with-files/using-files/working-with-non-code-files#working-with-jupyter-notebook-files-on-github)

## Parameter input

| Parameter | Arti | Satuan | Contoh awal |
| --- | --- | --- | ---: |
| `w` | Laju alir massa yang harus dibuang (*required relieving rate*) | kg/jam | 10.000 |
| `ps` | Tekanan set PSV | barg | 10 |
| `pc` | *Superimposed backpressure* | barg | 1 |
| `pv` | *Built-up backpressure* | barg | 1 |
| `ro` | Overpressure sebagai persentase tekanan set | % | 10 |
| `t` | Temperatur gas saat pelepasan | °C | 60 |
| `mw` | Massa molekul gas | kg/kmol | 44,1 |
| `z` | Faktor kompresibilitas gas | tanpa satuan | 0,88 |
| `k` | Rasio panas spesifik | tanpa satuan | 1,13 |
| `kd` | Koefisien *discharge* | tanpa satuan | 0,975 |
| `kc` | Faktor kombinasi *rupture disk* | tanpa satuan | 1 |
| `kb` | Faktor koreksi *backpressure* pada cabang kritis | tanpa satuan | 1 |

Kode membutuhkan angka berhingga dan mewajibkan semua input selain `pc` lebih besar dari nol. Syarat tambahannya adalah `k > 1` dan `0 < P2 < P1`. Karena itu, `pv = 0` dan `t = 0` ditolak oleh validasi implementasi ini.

## Alur perhitungan

1. `PSVInput` menyimpan input. Fungsi `calculate_psv()` memeriksa nilainya dan menghitung tekanan absolut dalam bara. Kode memakai `P1 = ps × (1 + ro/100) + 1.01325` dan `P2 = pc + pv + 1.01325`.
2. Fungsi membandingkan `P2` dengan tekanan kritis `Pcf`. Jika `P2 < Pcf`, kode memakai koefisien `C` untuk aliran kritis. Jika `P2 ≥ Pcf`, kode memakai koefisien `F2` untuk aliran subkritis. Nilai koefisien yang tidak dipakai pada cabang aktif ditampilkan sebagai nol.
3. Kode menghitung luas yang dibutuhkan dalam mm² dan memilih orifice terkecil yang memenuhi luas tersebut. Pemilihan memakai nilai luas sebelum pembulatan dan tabel ukuran D hingga T dari VBA.
4. `PSVResult` menyimpan hasil, termasuk `Wr`, yaitu kapasitas hitung pada orifice yang dipilih dalam kg/jam. Jika luas yang dibutuhkan melebihi 16.774 mm², notebook menampilkan status melebihi ukuran T dan kapasitas tidak tersedia.

Keluaran antara mencakup `Ns` (selisih `ps − pc` dalam barg), `Rv` (persentase *built-up backpressure* terhadap tekanan set), `Rt` (persentase total *backpressure* terhadap tekanan set), dan `R` (rasio tekanan absolut `P2/P1`).

## Contoh hasil

Gunakan nilai awal dari tabel input untuk contoh kritis. Untuk contoh subkritis, ubah hanya `pv` dari `1.0` menjadi `6.0`.

| Contoh | `pv` (barg) | `P2` (bara) | Luas dibutuhkan (mm²) | Orifice dan luas (mm²) | `Wr` (kg/jam) |
| --- | ---: | ---: | ---: | --- | ---: |
| Kritis | 1,00 | 3,01 | 878,65 | K · 1.187 | 13.509,33 |
| Subkritis | 6,00 | 8,01 | 5.007,89 | Q · 7.096 | 14.169,64 |

## Catatan rumus subkritis

Untuk persamaan laju massa subkritis pada API 520 Part I, Persamaan (19) memakai koefisien `17,9` dengan tekanan absolut dalam kPa. Koefisien ekuivalennya adalah `0,179` ketika `P1` dan `P2` dinyatakan dalam bara. Cabang VBA yang direplikasi memakai koefisien implisit `1` dengan tekanan dalam bara. Dengan input yang sama, luas dari rumus VBA sekitar 5,59 kali luas dari Persamaan (19). Perbedaan ini dapat mengubah pemilihan orifice dan kapasitas yang dihitung. [API 520 Part I, §5.6.4.1](https://dl.eiepd.com/libraries/product/psv-sizing/API-520-Part-1-Jun-2020-10th-Edition-Marked.pdf#page=84)
