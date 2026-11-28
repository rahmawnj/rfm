# BAB I
# PENDAHULUAN

**Judul sementara:** Analisis Segmentasi Pelanggan E-Commerce Menggunakan Metode RFM dan Algoritma K-Means dengan Pendekatan CRISP-DM

> **Status dokumen:** Draf awal. Struktur subbab mengikuti kutipan pedoman tugas akhir yang diberikan, yaitu 1.1 sampai 1.6. Sitasi dan keputusan teknis yang masih perlu diverifikasi ditandai pada catatan penyempurnaan di bagian akhir dokumen.

## 1.1 Latar Belakang Masalah

Perkembangan teknologi informasi telah mendorong perubahan aktivitas perdagangan dari transaksi secara langsung menjadi transaksi melalui platform digital. E-commerce memberikan kemudahan bagi masyarakat untuk mencari, membandingkan, dan membeli berbagai produk tanpa harus datang ke toko secara fisik. Aktivitas tersebut menghasilkan data transaksi dalam jumlah besar, seperti informasi pelanggan, waktu pembelian, jumlah transaksi, serta nilai pembelian. Data transaksi tidak hanya berfungsi sebagai catatan kegiatan penjualan, tetapi juga berpotensi dimanfaatkan untuk menghasilkan informasi yang mendukung pengambilan keputusan bisnis.

Persaingan antarplatform dan penjual e-commerce membuat pemahaman terhadap perilaku pelanggan menjadi salah satu aspek penting dalam mempertahankan keberlangsungan bisnis. Setiap pelanggan dapat memiliki pola transaksi yang berbeda. Sebagian pelanggan melakukan pembelian secara rutin dengan nilai transaksi relatif tinggi, sedangkan pelanggan lainnya hanya melakukan pembelian sesekali atau sudah lama tidak melakukan transaksi. Apabila seluruh pelanggan diperlakukan dengan pendekatan pemasaran yang sama, strategi yang diterapkan berpotensi kurang sesuai dengan kebutuhan dan karakteristik masing-masing kelompok pelanggan.

Salah satu pendekatan yang dapat digunakan untuk menganalisis perilaku transaksi pelanggan adalah segmentasi pelanggan. Segmentasi pelanggan merupakan proses mengelompokkan pelanggan ke dalam beberapa kelompok berdasarkan kesamaan karakteristik tertentu. Hasil segmentasi dapat membantu pelaku usaha memperoleh gambaran mengenai kelompok pelanggan yang memiliki pola transaksi serupa. Informasi tersebut berpotensi digunakan sebagai bahan pertimbangan dalam menyusun strategi pemasaran, seperti program retensi pelanggan, pemberian promosi, pengembangan program loyalitas, serta penentuan prioritas komunikasi pemasaran.

Dalam penelitian ini, karakteristik pelanggan dibentuk menggunakan metode RFM yang terdiri dari tiga variabel, yaitu Recency, Frequency, dan Monetary. Recency menggambarkan jarak waktu sejak transaksi terakhir pelanggan, Frequency menunjukkan jumlah atau frekuensi transaksi yang dilakukan pelanggan dalam periode pengamatan, sedangkan Monetary menggambarkan nilai uang dari transaksi pelanggan. Ketiga variabel tersebut digunakan karena dapat merepresentasikan aspek kebaruan transaksi, intensitas pembelian, dan nilai transaksi pelanggan. Dengan demikian, RFM dapat digunakan untuk menyusun representasi perilaku transaksi pelanggan berdasarkan data historis.

Setelah karakteristik pelanggan dibentuk menggunakan RFM, proses pengelompokan dilakukan dengan algoritma K-Means. K-Means merupakan salah satu algoritma clustering dalam pendekatan unsupervised learning yang mengelompokkan data berdasarkan kedekatan karakteristik terhadap pusat cluster. Algoritma ini membagi data ke dalam sejumlah cluster yang ditentukan, kemudian memperbarui pusat cluster berdasarkan anggota pada masing-masing kelompok hingga proses mencapai kondisi berhenti. Penerapan K-Means diharapkan dapat menghasilkan kelompok pelanggan dengan karakteristik RFM yang relatif serupa di dalam cluster dan berbeda antarcluster.

Proses penelitian data mining memerlukan tahapan yang sistematis agar pengolahan data, pemodelan, dan evaluasi dapat dilakukan secara terarah. Oleh karena itu, penelitian ini menggunakan kerangka Cross-Industry Standard Process for Data Mining (CRISP-DM). CRISP-DM terdiri atas enam tahapan, yaitu Business Understanding, Data Understanding, Data Preparation, Modeling, Evaluation, dan Deployment. Tahapan tersebut digunakan untuk mengarahkan proses penelitian mulai dari pemahaman permasalahan segmentasi pelanggan, pemeriksaan dataset, persiapan data transaksi dan pembentukan variabel RFM, penerapan K-Means, evaluasi hasil clustering, hingga penyajian hasil segmentasi.

Dataset yang digunakan dalam penelitian ini adalah Brazilian E-Commerce Public Dataset by Olist. Dataset tersebut berisi sejumlah informasi terkait aktivitas transaksi pada platform e-commerce Olist, termasuk data pesanan, pelanggan, pembayaran, dan produk. Ketersediaan beberapa tabel yang saling berkaitan memungkinkan data transaksi diolah untuk membentuk karakteristik pelanggan. Sebelum digunakan dalam pemodelan, data perlu diperiksa dan dipersiapkan agar informasi transaksi yang digunakan sesuai dengan kebutuhan perhitungan RFM. Pemilihan dataset publik juga memungkinkan proses penelitian dijelaskan dan direproduksi berdasarkan sumber data yang dapat diakses.

Penggunaan RFM dan K-Means dalam segmentasi pelanggan telah dibahas dalam berbagai penelitian terdahulu. Namun, hasil segmentasi dapat dipengaruhi oleh karakteristik dataset, periode pengamatan, proses pembersihan data, pembentukan variabel, normalisasi, serta penentuan jumlah cluster. Oleh sebab itu, penerapan metode yang sama pada dataset tertentu tetap memerlukan proses pengolahan dan evaluasi yang jelas. Penelitian ini tidak menempatkan kebaruan pada penciptaan algoritma baru, melainkan pada pelaksanaan tahapan analisis yang terstruktur terhadap dataset Olist, evaluasi kualitas cluster yang terbentuk, serta interpretasi karakteristik setiap segmen berdasarkan nilai RFM.

Evaluasi hasil clustering diperlukan untuk menilai apakah kelompok yang terbentuk memiliki kualitas pengelompokan yang memadai. Penelitian ini merencanakan penggunaan Silhouette Score dan Davies-Bouldin Index sebagai metrik evaluasi. Silhouette Score digunakan untuk menilai kedekatan suatu data terhadap cluster-nya dibandingkan dengan cluster lain, sedangkan Davies-Bouldin Index digunakan untuk mengukur kemiripan antarcluster berdasarkan sebaran anggota dan jarak antarpusat cluster. Hasil evaluasi tersebut akan digunakan sebagai dasar dalam menilai konfigurasi clustering yang diuji, bukan sebagai satu-satunya dasar untuk menentukan makna bisnis dari setiap segmen.

Secara praktis, hasil penelitian diharapkan dapat memberikan gambaran kelompok pelanggan berdasarkan perilaku transaksi yang tercermin pada variabel Recency, Frequency, dan Monetary. Informasi tersebut dapat menjadi bahan pertimbangan dalam merancang pendekatan pemasaran yang lebih terarah. Sebagai contoh, kelompok pelanggan dengan transaksi terakhir yang sudah lama dapat menjadi perhatian dalam program aktivasi kembali, sedangkan kelompok pelanggan dengan frekuensi dan nilai transaksi tinggi dapat dipertimbangkan dalam program loyalitas. Rekomendasi strategi tetap perlu disesuaikan dengan karakteristik aktual cluster yang diperoleh dari hasil penelitian.

Berdasarkan uraian tersebut, penelitian ini dilakukan untuk menganalisis segmentasi pelanggan e-commerce menggunakan metode RFM dan algoritma K-Means dengan pendekatan CRISP-DM pada Brazilian E-Commerce Public Dataset by Olist. Penelitian difokuskan pada pembentukan karakteristik pelanggan, penerapan clustering, evaluasi kualitas cluster, dan interpretasi hasil segmentasi. Hasil penelitian diharapkan dapat menambah referensi penerapan data mining pada analisis perilaku pelanggan serta memberikan informasi yang dapat dimanfaatkan sebagai dasar pertimbangan dalam penyusunan strategi pemasaran.

## 1.2 Rumusan Masalah

Berdasarkan latar belakang yang telah diuraikan, permasalahan dalam penelitian ini berkaitan dengan belum tersusunnya pengelompokan pelanggan berdasarkan karakteristik transaksi yang dapat digunakan untuk membedakan pola perilaku pelanggan. Perbedaan waktu transaksi terakhir, frekuensi pembelian, dan nilai transaksi menyebabkan pelanggan memiliki karakteristik yang beragam. Oleh karena itu, diperlukan proses pengolahan data dan clustering untuk memperoleh kelompok pelanggan berdasarkan karakteristik tersebut.

Rumusan masalah dalam penelitian ini adalah sebagai berikut:

1. Bagaimana membentuk karakteristik pelanggan e-commerce menggunakan variabel Recency, Frequency, dan Monetary berdasarkan Brazilian E-Commerce Public Dataset by Olist?
2. Bagaimana menerapkan algoritma K-Means untuk melakukan segmentasi pelanggan berdasarkan variabel RFM melalui tahapan CRISP-DM?
3. Bagaimana kualitas hasil clustering berdasarkan evaluasi Silhouette Score dan Davies-Bouldin Index serta bagaimana karakteristik dari setiap cluster yang terbentuk?

## 1.3 Batasan Masalah

Agar penelitian lebih terarah dan pembahasan tetap berfokus pada tujuan yang telah ditetapkan, batasan masalah dalam penelitian ini adalah sebagai berikut:

1. Penelitian berfokus pada segmentasi pelanggan e-commerce, bukan segmentasi produk maupun klasifikasi pelanggan.
2. Dataset yang digunakan adalah Brazilian E-Commerce Public Dataset by Olist yang tersedia untuk keperluan penelitian.
3. Unit analisis dalam penelitian adalah pelanggan yang dapat diidentifikasi berdasarkan data transaksi pada dataset.
4. Variabel yang digunakan untuk membentuk karakteristik pelanggan adalah Recency, Frequency, dan Monetary (RFM).
5. Recency dihitung berdasarkan jarak waktu antara tanggal acuan pengamatan dan tanggal transaksi terakhir pelanggan; Frequency dihitung berdasarkan jumlah transaksi pelanggan; dan Monetary dihitung berdasarkan nilai transaksi pelanggan sesuai definisi operasional yang ditetapkan pada tahap persiapan data.
6. Algoritma yang digunakan untuk proses pengelompokan adalah K-Means dalam pendekatan unsupervised learning.
7. Kerangka kerja proses data mining yang digunakan adalah CRISP-DM, meliputi Business Understanding, Data Understanding, Data Preparation, Modeling, Evaluation, dan Deployment.
8. Evaluasi kualitas clustering direncanakan menggunakan Silhouette Score dan Davies-Bouldin Index. Pengujian jumlah cluster dan konfigurasi pemodelan akan dijelaskan pada BAB III.
9. Output penelitian berupa hasil pengelompokan pelanggan, evaluasi clustering, deskripsi karakteristik setiap cluster berdasarkan variabel RFM, serta interpretasi dan rekomendasi yang disusun berdasarkan hasil analisis.
10. Penelitian tidak membangun sistem e-commerce baru dan tidak menguji dampak rekomendasi pemasaran melalui eksperimen langsung terhadap pelanggan.

## 1.4 Tujuan Penelitian

Tujuan yang ingin dicapai dalam penelitian ini adalah sebagai berikut:

1. Mengolah data transaksi pada Brazilian E-Commerce Public Dataset by Olist untuk membentuk karakteristik pelanggan berdasarkan variabel Recency, Frequency, dan Monetary.
2. Menerapkan algoritma K-Means melalui tahapan CRISP-DM untuk menghasilkan segmentasi pelanggan e-commerce berdasarkan karakteristik RFM.
3. Mengevaluasi kualitas hasil clustering menggunakan Silhouette Score dan Davies-Bouldin Index serta menganalisis karakteristik setiap cluster yang terbentuk.

## 1.5 Manfaat Penelitian

Manfaat yang diharapkan dari pelaksanaan penelitian ini terdiri atas manfaat teoritis dan manfaat praktis sebagai berikut:

### 1.5.1 Manfaat Teoritis

Penelitian ini diharapkan dapat memberikan kontribusi dalam pengembangan ilmu pengetahuan, khususnya pada bidang data mining dan analisis perilaku pelanggan. Penelitian ini dapat menambah referensi mengenai penerapan metode RFM untuk membentuk karakteristik pelanggan serta algoritma K-Means untuk melakukan segmentasi pelanggan e-commerce dengan menggunakan tahapan CRISP-DM. Selain itu, hasil dan tahapan penelitian ini diharapkan dapat menjadi bahan rujukan bagi penelitian selanjutnya yang membahas segmentasi pelanggan, baik dengan menggunakan dataset, variabel, algoritma clustering, maupun metode evaluasi yang berbeda.

### 1.5.2 Manfaat Praktis

Secara praktis, hasil penelitian ini diharapkan dapat memberikan informasi kepada pelaku usaha e-commerce mengenai pengelompokan pelanggan berdasarkan pola transaksi yang tercermin dalam variabel Recency, Frequency, dan Monetary. Informasi tersebut dapat dimanfaatkan sebagai bahan pertimbangan dalam menyusun strategi pemasaran yang lebih terarah, menentukan prioritas program loyalitas, merancang promosi, serta mengidentifikasi kelompok pelanggan yang perlu mendapatkan pendekatan retensi atau aktivasi kembali. Dengan demikian, hasil segmentasi dapat membantu pelaku usaha memahami karakteristik pelanggan sebagai salah satu dasar dalam pengambilan keputusan bisnis.

## 1.6 Metode Penelitian

Metode penelitian yang digunakan adalah pendekatan kuantitatif dengan teknik data mining. Penelitian dilakukan dengan mengolah data transaksi pelanggan untuk membentuk variabel RFM, kemudian menerapkan algoritma K-Means guna menghasilkan segmentasi pelanggan. Seluruh proses penelitian disusun menggunakan kerangka CRISP-DM agar tahapan analisis berjalan secara sistematis.

### 1.6.1 Metode Pengumpulan Data

Data yang digunakan merupakan data sekunder yang diperoleh dari Brazilian E-Commerce Public Dataset by Olist. Dataset tersebut memuat data transaksi dan informasi pendukung yang diperlukan untuk mengidentifikasi pelanggan serta menghitung variabel RFM. Pengumpulan data dilakukan melalui dokumentasi, yaitu memperoleh dan menggunakan dataset publik beserta dokumentasi struktur tabel dan atributnya. Data yang digunakan akan diseleksi sesuai kebutuhan penelitian.

### 1.6.2 Metode Analisis Data

Analisis data dilakukan dengan mengikuti enam tahapan CRISP-DM sebagai berikut:

1. **Business Understanding**  
   Menentukan tujuan analisis, yaitu menghasilkan segmentasi pelanggan berdasarkan pola transaksi untuk memperoleh gambaran karakteristik kelompok pelanggan.

2. **Data Understanding**  
   Mengidentifikasi struktur dataset, memahami atribut dan hubungan antartabel, memeriksa kelengkapan data, serta melakukan eksplorasi awal terhadap data transaksi.

3. **Data Preparation**  
   Memilih tabel dan atribut yang relevan, menggabungkan data yang diperlukan, menangani data yang tidak sesuai, menentukan unit analisis pelanggan, menetapkan tanggal acuan, serta menghitung Recency, Frequency, dan Monetary. Tahap ini juga mencakup pemeriksaan distribusi dan penyiapan data untuk pemodelan, termasuk normalisasi apabila diperlukan.

4. **Modeling**  
   Menerapkan algoritma K-Means terhadap data pelanggan yang telah dibentuk berdasarkan variabel RFM. Pada tahap ini dilakukan pengujian konfigurasi dan jumlah cluster yang sesuai dengan rancangan eksperimen penelitian.

5. **Evaluation**  
   Mengevaluasi hasil clustering menggunakan Silhouette Score dan Davies-Bouldin Index. Hasil evaluasi digunakan bersama pemeriksaan karakteristik cluster untuk menilai kualitas dan keterjelasan segmentasi.

6. **Deployment**  
   Menyajikan hasil segmentasi dalam bentuk tabel, visualisasi, dan uraian karakteristik setiap cluster. Hasil tersebut kemudian diinterpretasikan menjadi informasi dan rekomendasi yang relevan dengan perilaku transaksi pelanggan.

### 1.6.3 Hipotesis Penelitian

Penelitian ini bersifat eksploratif dan menggunakan algoritma clustering dalam pendekatan unsupervised learning. Oleh karena itu, penelitian tidak menetapkan hipotesis hubungan sebab-akibat atau hipotesis klasifikasi yang harus dibuktikan. Analisis difokuskan pada pembentukan kelompok pelanggan dan evaluasi kualitas cluster berdasarkan variabel RFM.

---

## Catatan Penyempurnaan Draf

Bagian ini merupakan catatan kerja dan **bukan bagian dari naskah BAB I yang akan dikumpulkan**.

1. Struktur BAB I mengikuti kutipan pedoman yang diberikan: 1.1 Latar Belakang Masalah, 1.2 Rumusan Masalah, 1.3 Batasan Masalah, 1.4 Tujuan Penelitian, 1.5 Manfaat Penelitian, dan 1.6 Metode Penelitian. Tidak ditambahkan subbab Identifikasi Masalah atau Sistematika Penulisan karena tidak tercantum pada bagian pedoman yang dikirim.
2. Sitasi ilmiah belum dimasukkan karena daftar pustaka dan isi lengkap artikel rujukan perlu diverifikasi terlebih dahulu. Setiap klaim tentang tren e-commerce, teori RFM, K-Means, CRISP-DM, dan penelitian terdahulu harus dilengkapi sitasi dari sumber yang benar-benar dibaca.
3. Perlu dipastikan definisi Frequency yang digunakan: jumlah order/transaksi atau jumlah item pembelian. Definisi ini harus konsisten dengan struktur dataset dan tujuan penelitian.
4. Perlu ditetapkan tanggal acuan Recency, periode pengamatan, aturan transaksi yang dihitung, dan definisi Monetary (misalnya nilai pembayaran atau nilai penjualan). Keputusan tersebut harus dijelaskan secara operasional pada BAB III.
5. Perlu dipastikan apakah preprocessing menggunakan standardisasi/normalisasi, penanganan outlier, dan teknik penentuan jumlah cluster. Jangan menyatakan langkah tersebut sebagai keputusan final sebelum eksperimen dilakukan.
6. Silhouette Score dan Davies-Bouldin Index adalah metrik evaluasi internal clustering. Interpretasi hasil tidak boleh hanya bergantung pada angka metrik; profil setiap cluster juga harus dianalisis.
7. Bagian kebaruan pada latar belakang sengaja dirumuskan secara hati-hati. Jangan mengklaim bahwa kombinasi RFM, K-Means, CRISP-DM, dan dataset Olist merupakan hal baru sebelum membandingkannya dengan penelitian terdahulu.
8. Format margin, jenis huruf, spasi, indentasi, penomoran halaman, dan format daftar perlu dicocokkan lagi dengan keseluruhan pedoman kampus. Pengaturan dokumen Word sementara mengikuti format akademik umum dan perlu disesuaikan setelah pedoman lengkap dibaca.
