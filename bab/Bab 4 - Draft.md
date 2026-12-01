## **BAB IV**

## **KESIMPULAN DAN SARAN**

### **4.1 Kesimpulan**

Penelitian ini membandingkan tiga strategi seleksi klien pada FedAvg, yaitu _random selection_, Oort, dan FairFedCS. Perbandingan dilakukan pada MNIST dan CIFAR-10 dengan tiga tingkat _label skew_ (α = 0,1; 0,5; 1,0) melalui 90 eksperimen simulasi dengan 50 klien, 5 klien per ronde, dan 100 ronde. Berdasarkan hasil dan pembahasan pada Bab III, kesimpulan penelitian ini adalah sebagai berikut.

1. **Pengaruh strategi seleksi klien (rumusan masalah 1).** Strategi seleksi klien tidak berpengaruh signifikan terhadap akurasi global akhir di kedua dataset (ANOVA dua arah: MNIST p = 0,419; CIFAR-10 p = 0,820). Pengaruh strategi terhadap keadilan akurasi antarklien juga tidak signifikan sebagai efek utama. Satu-satunya perbedaan yang bertahan pada uji ketahanan adalah keunggulan _random selection_ pada CIFAR-10 α = 1,0. Sebaliknya, strategi berpengaruh signifikan dan besar terhadap dua aspek lain.
   - **Keadilan partisipasi.** Urutannya sama di semua kondisi, yaitu _random selection_ paling merata, diikuti FairFedCS, lalu Oort (η²p = 0,739 pada MNIST dan 0,910 pada CIFAR-10).
   - **Efisiensi waktu simulasi.** Oort mencapai target akurasi 1,28–3,19 kali lebih cepat daripada _random selection_. Waktu seluruh pelatihannya juga 38–64% lebih singkat. Keunggulan ini berasal dari durasi ronde yang lebih pendek, bukan dari jumlah ronde yang lebih sedikit.
2. **Pengaruh tingkat _label skew_ terhadap _trade-off_ (rumusan masalah 2).** Tingkat _label skew_ berpengaruh signifikan dan jauh lebih besar daripada strategi, baik terhadap akurasi global (η²p 0,421–0,913) maupun keadilan akurasi antarklien (η²p 0,561–0,943). Semakin kecil α, semakin rendah akurasi global dan semakin timpang akurasi antarklien. Namun, tidak terdapat _trade-off_ antara keduanya, karena keduanya memburuk bersamaan (korelasi Spearman A1–B1 sebesar −0,90 pada CIFAR-10 dan −0,76 pada MNIST). Tingkat _label skew_ juga tidak mengubah pengaruh strategi terhadap akurasi global secara signifikan. _Trade-off_ yang nyata dalam penelitian ini hanya muncul antara efisiensi waktu dan pemerataan partisipasi.
3. **Konsistensi pola lintas dataset (rumusan masalah 3).** Pola pengaruh _label skew_ dan pola keadilan partisipasi konsisten antara MNIST dan CIFAR-10 sepanjang rentang α. Urutan strategi pada keadilan partisipasi identik di semua α pada kedua dataset (Kendall τ dalam α = 1,00). Untuk akurasi global dan keadilan akurasi antarklien, ANOVA tiga arah tidak menemukan inkonsistensi yang signifikan. Namun, urutan strategi pada kedua metrik tersebut tidak stabil antardataset, karena selisih antarstrategi berada dalam rentang variasi acak antar-_seed_. Jadi, yang konsisten pada kedua metrik tersebut adalah tidak adanya efek strategi, bukan urutan strateginya.

Secara keseluruhan, dalam batas simulasi penelitian ini, pilihan strategi seleksi klien terutama menentukan dua hal, yaitu cara partisipasi dibagi di antara klien dan lama waktu pelatihan. Akurasi global dan keadilan akurasi antarklien lebih ditentukan oleh tingkat _label skew_ daripada oleh strategi seleksi.

### **4.2 Saran**

#### **4.2.1 Saran untuk Penelitian Selanjutnya**

Saran berikut disusun berdasarkan keterbatasan penelitian pada Subbab 3.6.

1. **Menambahkan skenario data berderau.** Keunggulan FairFedCS pada paper aslinya diperoleh pada klien dengan proporsi data berderau yang berbeda. Skenario ini perlu diuji untuk mengetahui apakah mekanisme reputasi FairFedCS memberi manfaat ketika kualitas data antarklien benar-benar berbeda.
2. **Memisahkan data evaluasi.** Akurasi per klien sebaiknya diukur pada data uji lokal yang terpisah dari data latih. Selain itu, _Shapley Value_ FairFedCS sebaiknya dihitung pada data validasi yang terpisah dari data uji akurasi global. Kedua perubahan ini menghilangkan sifat optimis metrik B1 dan potensi kebocoran informasi pada FairFedCS.
3. **Memisahkan _label skew_ dari _quantity skew_.** Partisi yang menjaga jumlah data per klien tetap sama, tetapi mengubah distribusi labelnya, dapat menunjukkan apakah pengaruh α berasal dari ketimpangan label, ketimpangan jumlah data, atau keduanya.
4. **Memperbesar daya uji statistik.** Jumlah _seed_ per sel dapat ditambah, dan desain berpasangan per _seed_ dapat dimanfaatkan dengan model efek campuran (_mixed-effects model_). Kedua langkah ini membantu mendeteksi efek kecil, terutama efek interaksi dan perbedaan keadilan akurasi antarklien.
5. **Menguji skala dan konfigurasi lain.** Penelitian lanjutan dapat menggunakan jumlah klien yang lebih besar, fraksi partisipasi yang berbeda, dan jumlah ronde yang lebih banyak, untuk melihat apakah ketiadaan perbedaan akurasi tetap bertahan ketika kesempatan setiap klien untuk terpilih lebih kecil.
6. **Menguji implementasi yang lebih dekat dengan paper.** Penelitian lanjutan dapat mengaktifkan batas partisipasi Oort dan menggunakan inisialisasi reputasi FairFedCS sesuai paper. Hasilnya dapat menunjukkan sejauh mana kesimpulan penelitian ini bergantung pada penyesuaian implementasi.
7. **Menggunakan model heterogenitas perangkat yang lebih realistis.** Efisiensi waktu Oort bergantung pada asumsi distribusi log-normal. Penggunaan jejak (_trace_) perangkat nyata, ketersediaan klien yang berubah-ubah, atau pengujian pada perangkat fisik dapat menguji kekokohan keunggulan tersebut. Waktu komputasi di sisi server juga perlu diukur sebagai metrik, karena FairFedCS membutuhkan waktu eksekusi sekitar 5–10 kali lebih lama daripada strategi lain.
8. **Menggabungkan seleksi klien dengan metode lain.** Karena akurasi pada _label skew_ berat lebih ditentukan oleh tingkat _label skew_ daripada strategi seleksi, penelitian lanjutan dapat mengkaji kombinasi strategi seleksi dengan algoritma agregasi atau pelatihan lokal yang dirancang untuk data Non-IID.

#### **4.2.2 Saran Praktis**

Dalam batas simulasi penelitian ini, saran bagi pengembang sistem FL dengan data _label skew_ adalah sebagai berikut.

1. Strategi seleksi klien sebaiknya tidak diandalkan untuk meningkatkan akurasi global pada _label skew_ berat. Upaya tersebut lebih tepat diarahkan pada cara pelatihan atau agregasi.
2. Bila waktu pelatihan menjadi prioritas dan kemampuan perangkat klien sangat beragam, Oort dapat dipertimbangkan. Namun, ketimpangan partisipasi yang ditimbulkannya, terutama pada _label skew_ berat, perlu dipantau atau dibatasi.
3. Bila pemerataan kesempatan berpartisipasi menjadi prioritas, _random selection_ memberikan hasil terbaik tanpa mengorbankan akurasi dan tanpa biaya komputasi tambahan. FairFedCS merupakan jalan tengah, tetapi menambah biaya komputasi di sisi server untuk menghitung _Shapley Value_.
