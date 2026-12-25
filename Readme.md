ULin: Unit Layanan Insiden dan Notifikasi
Dokumen Ringkasan Karya | AXIS 2026 Frontend Development Competition

Kategori B		: Organizational Management & Governance
Identitas Tim
Nama Tim        :Oryphem
Program Studi   :Teknik Informatika Multimedia
Nama Ketua      :Baits Rika Saputra, NIM: 236651071
Nama Anggota 2  :Ihsan Gunawan, NIM 236652029
Nama Anggota 3  :Syarifah Alsya Zahra, NIM 246651040
Nama Anggota 4  :Fadilla Eka Putri, NIM 246651041
Perguruan Tinggi: Politeknik Negeri Samarinda
Status proyek	: Siap dinilai


1. Ringkasan Proyek
Di kota Samarinda pengelolaan satu kejadian saja bisa dilakukan oleh lebih dari satu lembaga yang memiliki kewenangan atas kejadian tersebut. Misalnya saat penanganan banjir lembaga seperti BPBD, PUPR, Dinkes bahkan kelurahan bisa terlibat. Dalam kasus dimana pengelolaan dilakukan oleh banyak pihak maka diperlukan proses koordinasi untuk memastikan tidak ada duplikasi pekerjaan, tidak ada pihak yang terlibat mengabaikan laporan dan juga status penanganan laporan tersebut bisa dipantau. Oleh karena itu, ULIN dibentuk sebagai proses koordinasi dalam pengelolaan laporan di kota Samarinda.
ULIN memiliki sistem dimana laporan ditangani melalui verifikasi laporan, rekomendasi dari lembaga, pengenalan PJ Utama dan koordinasi dengan lembaga pendukung lainnya. Setiap langkah memiliki pelacakan kemajuan dan verifikasi bukti sebelum laporan dianggap selesai. Melalui proses ini ULIN berusaha untuk mendefinisikan tanggung jawab dari setiap lembaga dan juga meningkatkan akuntabilitas.


2. Kategori Studi Kasus
Kategori terpilih: B. Organizational Management & Governance. 


3. Fitur Utama
No.	Fitur	Peran pengguna	Keterangan
1	Navigasi panel	Semua peran	Menu untuk pengajuan, persetujuan, peta, tindak lanjut, pelacakan, dan audit trail
2	Pencarian dan pelacakan permohonan	Pemohon, pimpinan	Menemukan permohonan dan memantau statusnya
3	Pengajuan dan persetujuan berjenjang	Pemohon, kepala unit, pimpinan	Permohonan diajukan, diverifikasi, lalu disetujui, direvisi, atau ditolak
4	Peta respons, bukti tindak lanjut, dan audit trail	Pimpinan, petugas	Melihat titik kritis, mengunggah bukti, dan menelusuri riwayat


4. Teknologi yang Digunakan
•	Teknologi frontend: Laravel Blade, Tailwind CSS 4, JavaScript, Vite, Leaflet (OpenStreetMap), dan Font Awesome.
•	Sumber data: Database MySQL, dengan data simulasi dari seeder untuk demo.
•	Hosting: Shared hosting.


5. Alur Pengguna
1.	Pemohon memilih insiden dan kategori layanan, menentukan urgensi dan lokasi, mengisi rincian, melampirkan berkas, lalu mengirim.
2.	Verifikator dan Kepala Unit memeriksa kelengkapan serta kesiapan sumber daya.
3.	Pimpinan menyetujui, meminta revisi, atau menolak.
4.	Petugas lapangan menindaklanjuti dan mengunggah bukti.
5.	Status dan riwayatnya dapat dipantau di halaman Pelacakan dan Audit Trail.


6. Menjalankan Karya
Buka https://ulin.b4its.cloud, pilih Get Started, lalu gunakan Isi akun demo di halaman Login.



7. Pengujian Fungsional
Skenario	Hasil yang diharapkan	Hasil aktual	Status
Buka menu utama	Halaman tujuan tampil	Semua halaman menu terbuka tanpa error	Lulus
Coba fitur utama	Pengajuan masuk antrean dan dapat diproses	Tiket masuk antrean, status berubah, dan bukti tercatat di Audit Trail	Lulus
Navigasi papan ketik	Fokus dapat diikuti	Fokus terlihat dan menu serta form bisa digunakan	Lulus
Tampilan mobile	Antarmuka responsif	Tampilan menyesuaikan layar dan tombol mudah ditekan	Lulus

8. Tautan Karya
•	Website yang sudah di-deploy: https://ulin.b4its.cloud
•	Repository source code: https://github.com/b4its/ulin
•	Video demo (maksimal 3 menit): 


9. Akun Demonstrasi untuk Juri
Gunakan tombol Isi akun demo di halaman Login. Kredensial tambahan dikirim melalui kanal pengumpulan resmi.


10. Tim Pengembang
•	[Nama anggota, hanya jika disetujui untuk dipublikasikan]
11. Lisensi dan Atribusi


________________________________________
AXIS 2026
Where Innovation Meets Web Technology.

