# Laporan Praktik Mandiri  
## Simulasi Pemulihan Sistem Pasca Insiden Keamanan (Linux Recovery)

---

### Disusun oleh: 
#### Nama   : Dea Kristin Ginting
#### Kelas  : C 

---

## 1. Pendahuluan

### 1.1 Latar Belakang

Dalam praktik keamanan siber di dunia nyata, insiden tidak selalu berhenti pada tahap deteksi atau pencegahan. Banyak organisasi justru mengalami dampak terbesar ketika layanan utama mereka berhenti berfungsi akibat perubahan konfigurasi yang tidak sah, kerusakan sistem, atau kompromi terhadap komponen penting dari infrastruktur TI. Pada kondisi tersebut, kemampuan untuk melakukan pemulihan sistem secara cepat, terstruktur, dan terdokumentasi menjadi keterampilan yang sangat penting bagi seorang praktisi keamanan maupun
administrator sistem. 

Simulasi ini dirancang untuk membantu memahami bagaimana proses pemulihan dilakukan setelah sebuah insiden terjadi. Melalui skenario gangguan layanan pada server Linux, praktikan belajar mengidentifikasi indikasi kerusakan sistem melalui log dan status layanan, melakukan isolasi sistem untuk mencegah dampak lanjutan, memverifikasi integritas backup, hingga mengembalikan layanan ke kondisi operasional yang stabil.


### 1.2 Tujuan Praktik
Tujuan dari praktik ini:
- Memahami proses recovery sistem Linux
- Melakukan validasi backup
- Mengembalikan layanan ke kondisi normal

---

## 2. Lingkungan dan Tools

### 2.1 Spesifikasi Sistem
- Sistem Operasi: Linux
- Versi Docker: 29.4.2,
- Versi Docker Compose: v5.1.3

### 2.2 Tools yang Digunakan
- Docker
- Docker Compose
- Git
- Tools dalam container lab

---

## 3. Skenario Insiden

Sebuah server Linux internal digunakan untuk menjalankan layanan aplikasi internal perusahaan. Aplikasi tersebut berjalan menggunakan sebuah service sederhana yang mengontrol proses aplikasi.

Pada suatu waktu administrator mendapati bahwa layanan aplikasi tiba‑tiba berhenti dan tidak dapat dijalankan kembali. Setelah dilakukan pemeriksaan awal ditemukan
beberapa indikasi insiden keamanan, antara lain:

- Layanan aplikasi tidak dapat dijalankan
- Log aplikasi menunjukkan error dan aktivitas yang tidak normal
- Terdapat file mencurigakan pada direktori aplikasi
- Struktur file aplikasi kemungkinan telah berubah

Administrator mencurigai adanya perubahan tidak sah pada sistem yang menyebabkan aplikasi gagal berjalan. Untuk memastikan layanan kembali normal dan sistem tetap aman, administrator memutuskan untuk melakukan proses pemulihan sistem (system recovery) menggunakan backup yang tersedia.

---

## 4. Langkah-Langkah Praktik

### 4.1 Identifikasi Dampak Insiden
Berikut temuan dari `service-control status` dan `service-control logs` :

![alt text](image_4_1.png)

Hal ini mengindikasikan bahwa aplikasi mengalami kegagalan dan tidak dapat beroperasi sebagaimana mestinya.

Berdasarkan log yang diperoleh, terdapat beberapa temuan penting sebagai berikut:

1. Kondisi normal sebelum insiden

    Pada waktu 09:10:01 dan 09:10:06, sistem mencatat aktivitas healthy heartbeat, yang menunjukkan bahwa aplikasi masih berjalan dengan normal.

2. Indikasi aktivitas mencurigakan

    Pada pukul 09:12:44, muncul log: `security: unauthorized file drop detected in /lab/app`

    Hal ini menunjukkan adanya aktivitas tidak sah berupa penambahan file ke dalam direktori aplikasi, yang berpotensi merupakan indikasi kompromi sistem.

3. Kegagalan saat proses startup

    Pada pukul 09:13:02, tercatat: `app: startup failure - invalid bootstrap detected`

    Pesan ini menunjukkan bahwa proses inisialisasi aplikasi gagal, kemungkinan akibat perubahan atau kerusakan pada file penting aplikasi.

4. Aplikasi berhenti secara tidak normal

    Pada pukul 09:13:03, tercatat:
    `app: process exited unexpectedly`
    
    Hal ini menandakan bahwa aplikasi berhenti secara tiba-tiba dan tidak dapat melanjutkan operasinya.


### 4.2 Investigasi Sistem
- Pemeriksaan direktori `/lab/app`
- Identifikasi file mencurigakan. Ditemukan sebuah file `malware.sh`.

    ![alt text](image_4_2.png)


### 4.3 Containment (Isolasi)
File mencurigakan dihapus.

### 4.4 Validasi Backup
- Pemeriksaan file backup

    ![alt text](image_4_4.png)
- Hasil verifikasi checksum (`sha256sum`) menunjukkan bahwa file backup dapat digunakan
dengan aman untuk proses pemulihan sistem.


### 4.5 Proses Recovery
- Ekstraksi backup
- Pemulihan file aplikasi. Perintah ini akan mengekstrak arsip backup dan mengembalikan struktur file aplikasi yang sebelumnya mengalami kerusakan atau perubahan tidak sah. Jika sebelumnya terdapat file yang rusak atau telah dimodifikasi, proses ekstraksi akan mengganti file tersebut dengan versi yang bersih dari backup.

    ![alt text](image_4_5.png)

### 4.6 Menjalankan Kembali Service
- Perintah service-control start akan menjalankan kembali proses aplikasi yang terhenti akibat insiden.
- Status service setelah dijalankan adalah `running`, menunjukkan aplikasi berhasil berjalan.

    ![alt text](image_4_6.png)

### 4.7 Post-Incident Validation
- Analisis log setelah recovery.
Log menunjukkan bahwa aplikasi berhasil dijalankan tanpa error.
- Validasi struktur file aplikasi

    ![alt text](image_4_7.png)

### 4.8 Validasi Akhir Sistem
- Hasil `check-lab`

    ![alt text](image_4_8.png)
- Kesimpulan keberhasilan recovery

---

## 5. Timeline Insiden dan Pemulihan

| Waktu | Tahapan | Deskripsi |
|------|--------|----------|
| T0 | Insiden | Service gagal berjalan |
| T1 | Identifikasi | Analisis status dan log |
| T2 | Investigasi | Ditemukan file mencurigakan |
| T3 | Containment | File dihapus |
| T4 | Validasi Backup | Backup diverifikasi |
| T5 | Recovery | Restore file aplikasi |
| T6 | Restart Service | Service kembali berjalan |
| T7 | Validasi | Sistem dicek kembali |
| T8 | Final Check | Recovery berhasil |

---

## 6. Hasil dan Pembahasan

Insiden yang terjadi dalam simulasi ini menunjukkan bagaimana perubahan tidak sah pada sistem, khususnya pada direktori aplikasi, dapat berdampak langsung terhadap kegagalan layanan. Keberadaan file mencurigakan menjadi indikasi adanya potensi kompromi sistem yang mengganggu integritas aplikasi.

Proses recovery menggunakan backup menjadi solusi utama untuk mengembalikan integritas sistem. Validasi backup sebelum digunakan memastikan bahwa sumber pemulihan dalam kondisi aman dan tidak terpengaruh oleh insiden.

Setelah proses restore dilakukan, sistem kembali ke kondisi stabil yang ditunjukkan dengan:

- Layanan berjalan normal
- Tidak adanya error pada log
- Struktur file aplikasi kembali konsisten

Tahap post-incident validation juga menunjukkan pentingnya verifikasi menyeluruh setelah recovery. Hal ini bertujuan untuk memastikan bahwa tidak ada sisa artefak berbahaya dan sistem benar-benar telah pulih sepenuhnya.

---

## 7. Analisis

### 7.1 Perbedaan Recovery dan Remediation
Jawaban:

Recovery adalah proses mengembalikan sistem atau layanan ke kondisi operasional normal setelah terjadi insiden. Fokus utama recovery adalah pada pemulihan availability dan fungsi sistem agar dapat kembali digunakan. Remediation adalah proses memperbaiki akar penyebab insiden agar tidak terjadi kembali di masa depan. Remediation mencakup perbaikan kerentanan, patching sistem, perubahan konfigurasi, serta peningkatan kontrol keamanan.

### 7.2 Risiko Recovery Tanpa Validasi Backup
Jawaban:

Melakukan recovery tanpa validasi backup memiliki beberapa risiko, antara lain:
- Backup dapat dalam kondisi rusak (corrupt) sehingga proses recovery gagal
- Backup mungkin telah dimodifikasi atau terkompromi oleh pihak tidak sah
- Data yang dipulihkan tidak lengkap atau tidak konsisten
- Sistem dapat kembali mengalami error setelah recovery
- Risiko mengembalikan malware atau artefak berbahaya ke dalam sistem

### 7.3 Bagian yang Termasuk DRP
Jawaban:

Bagian dari praktik ini yang termasuk dalam Disaster Recovery Plan (DRP) meliputi:
- Validasi ketersediaan dan integritas backup
- Proses restore data dari backup
- Pemulihan file aplikasi dan konfigurasi sistem
- Restart layanan yang terdampak
- Verifikasi bahwa sistem kembali berjalan normal

### 7.4 Dampak Bisnis Jika Recovery Gagal
Jawaban:

Jika proses recovery gagal, dampak bisnis yang dapat terjadi antara lain:

- Layanan tidak tersedia (downtime) dalam waktu lama
- Kehilangan kepercayaan pengguna atau pelanggan
- Kerugian finansial akibat terganggunya operasional
- Potensi kehilangan data penting
- Reputasi organisasi menurun
- Pelanggaran terhadap SLA (Service Level Agreement)

### 7.5 Kontrol Keamanan Sebelum Insiden
Jawaban:

Beberapa kontrol keamanan yang seharusnya diterapkan sebelum insiden terjadi antara lain:

- Backup data secara berkala (harian/mingguan)
- Penyimpanan backup secara terpisah dan aman (offline/immutable)
- Monitoring integritas sistem (misalnya menggunakan tools seperti Wazuh atau AIDE)
- Penerapan prinsip least privilege pada akses sistem
- Patch dan update sistem secara rutin
- Implementasi logging dan monitoring yang baik
- Penggunaan antivirus atau mekanisme deteksi malware
- Dokumentasi dan pengujian Disaster Recovery Plan (DRP)

---

## 8. Bukti Eksekusi

(dapat dilihat pada bagian Langkah-Langkah Praktik)

---

## 9. Kesimpulan

Pemulihan sistem pasca insiden adalah proses terstruktur untuk memastikan integritas, availability, dan keberlangsungan layanan bisnis. Recovery yang baik adalah hasil dari persiapan, dokumentasi, dan latihan yang matang. 

---