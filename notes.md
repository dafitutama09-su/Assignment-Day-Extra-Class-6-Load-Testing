# 📊 Laporan Load Testing

**Website:** [https://resonance.dibimbing.id](https://resonance.dibimbing.id)
**Tools:** Apache JMeter
**Jenis Pengujian:** Load Testing

---

## 1. Persiapan

Pengujian dilakukan pada website resonance.dibimbing.id dengan mengidentifikasi API yang sering digunakan oleh user. Endpoint yang diuji dipilih berdasarkan alur utama penggunaan aplikasi, yaitu:

1. **POST Login** – autentikasi user
2. **GET My Ticket** – pengambilan data tiket
3. **POST Create Ticket** – pembuatan tiket baru

---

## 2. Eksekusi Load Testing

Load testing dijalankan menggunakan Apache JMeter dengan 50 virtual user untuk setiap endpoint.

---

### Endpoint: POST Login

**Summary Report:**

* Samples: **50**
* Average Response Time: **1601 ms**
* Min: **539 ms**
* Max: **3672 ms**
* Error Rate: **0%**
* Throughput: **±10.2 req/sec**

**Analisis:**
Endpoint login menunjukkan performa stabil dan mampu menangani beban tanpa error. Response time relatif konsisten sehingga proses autentikasi masih tergolong aman di bawah load 50 user.

---

### Endpoint: GET My Ticket

**Summary Report:**

* Samples: **50**
* Average Response Time: **1143 ms**
* Min: **202 ms**
* Max: **4177 ms**
* Error Rate: **10%**
* Throughput: **±11.0 req/sec**

**Analisis:**
Endpoint ini memiliki response time yang cepat, namun ditemukan error sebesar 10%. Hal ini mengindikasikan kemungkinan masalah pada pengelolaan session, token, atau ketergantungan terhadap data user ketika banyak request berjalan bersamaan.

---

### Endpoint: POST Create Ticket

**Summary Report:**

* Samples: **50**
* Average Response Time: **2443 ms**
* Min: **194 ms**
* Max: **12916 ms**
* Error Rate: **68.00%**
* Throughput: **±3.74 req/sec**

**Analisis:**
Endpoint create ticket mengalami tingkat error yang sangat tinggi, yaitu 68%, yang menunjukkan bahwa sebagian besar request gagal saat load meningkat. Hal ini mengindikasikan endpoint belum siap menangani concurrent request, kemungkinan disebabkan oleh:

* bottleneck pada proses write ke database
* validasi data yang berat
* dependency pada session atau CSRF token
* limitasi backend (rate limit / resource constraint)

---

## 3. Kesimpulan

Berdasarkan hasil load testing:

* **POST Login** stabil dan dapat menangani beban dengan baik
* **GET My Ticket** cukup cepat namun masih memiliki error
* **POST Create Ticket** memiliki performa terburuk dan tingkat kegagalan sangat tinggi

Sistem belum sepenuhnya siap menangani beban 50 user secara bersamaan, terutama pada operasi yang bersifat write (Create Ticket).

---

## 4. Rekomendasi

1. Lakukan optimasi proses create ticket (query, transaction, validation)
2. Perbaiki mekanisme session, CSRF, dan authentication handling
3. Tambahkan retry mechanism atau queue untuk request create
4. Implementasi rate limiting untuk menghindari overload
5. Lakukan load testing bertahap (10 → 25 → 50 user)

---