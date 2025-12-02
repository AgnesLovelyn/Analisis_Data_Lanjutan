README – Laporan Analisis Data Penjualan
1. Apa fungsi library pandas dalam analisis data?

Pandas digunakan untuk mengolah dan menganalisis data dalam bentuk tabel (DataFrame).
Dengan pandas kita bisa membaca file CSV, membersihkan data, memfilter, mengurutkan, menghitung statistik, dan membuat analisis dengan lebih mudah serta cepat.

2. Apa perbedaan antara matplotlib dan seaborn?

Matplotlib adalah library dasar untuk membuat grafik, memberikan kontrol penuh terhadap tampilan grafik tetapi tampilannya sederhana.
Seaborn adalah library visualisasi yang dibangun di atas matplotlib, tampilannya lebih menarik, modern, dan lebih mudah digunakan ketika membuat grafik statistik.

3. Mengapa perlu melakukan data cleaning sebelum analisis?

Data cleaning penting dilakukan untuk menghilangkan data kosong, duplikat, dan format yang salah.
Tujuannya agar hasil analisis lebih akurat dan tidak menyesatkan.

4. Fungsi apa yang digunakan untuk menampilkan 5 data pertama dari DataFrame?

Fungsi untuk menampilkan 5 data pertama adalah:

df.head()

5. Bagaimana cara menyimpan data hasil analisis ke file CSV?

Caranya adalah menggunakan perintah:

df.to_csv("nama_file.csv", index=False)


index=False digunakan agar indeks DataFrame tidak ikut disimpan ke dalam file.

📊 Hasil Visualisasi Data
1. Grafik Total Pendapatan Bersih per Produk
![Total pendapatan per produk](pendapatan_per_produk2.png)

2. Grafik Total Pendapatan per Produk
![Total pendapatan per produk](pendapatan_per_produk.png)

3. Grafik Tren Pendapatan Mingguan
![Total pendapatan per produk](tren_pendapatan.png)

4. Screenshot Output Analisis di VS Code
![Total pendapatan per produk](hasil_analisis.png)