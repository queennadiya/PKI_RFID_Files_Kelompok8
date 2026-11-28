# Sistem Presensi RFID (ESP32 + Website Lokal)

Sistem presensi mahasiswa berbasis RFID menggunakan ESP32, MFRC522, LCD, dan website lokal. Mahasiswa cukup menempelkan kartu RFID ke pembaca untuk mencatat kehadiran secara otomatis.

Data presensi disimpan di database laptop dan dapat dilihat melalui browser. Komunikasi antara ESP32 dan server diamankan menggunakan **ASCON-128** dan **EdDSA (Ed25519)**.

---

## Daftar Isi

1. [Persiapan](#1-persiapan)
2. [Download Project](#2-download-project)
3. [Instalasi Software](#3-instalasi-software)
4. [Rangkaian Hardware](#4-rangkaian-hardware)
5. [Konfigurasi Project](#5-konfigurasi-project)
6. [Menjalankan Sistem](#6-menjalankan-sistem)
7. [Cara Menggunakan Website](#7-cara-menggunakan-website)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Persiapan

### Hardware

Siapkan komponen berikut:

- ESP32 Dev Module
- RFID Reader MFRC522
- Kartu RFID MIFARE Classic
- LCD 16x2 I2C
- Buzzer pasif
- Kabel jumper dan breadboard
- Laptop dengan Wi-Fi dengan 2.4 Baud

### Software

Download dan instal software berikut:

| Software | Link Download |
|---|---|
| Python | [python.org](https://www.python.org/downloads/) |
| Arduino IDE | [arduino.cc](https://www.arduino.cc/en/software) |
| Driver ESP32 (jika diperlukan) | [CH340 Driver]((https://sparks.gogo.co.nz/ch340.html)) |

**Catatan:** Laptop dan ESP32 harus terhubung ke jaringan Wi-Fi yang sama. ESP32 hanya mendukung Wi-Fi 2,4 GHz.

---

## 2. Download Project

1. Buka repository GitHub project.
2. Klik tombol **Code**.
3. Pilih **Download ZIP**.
4. Ekstrak file ZIP ke komputer.
5. Buka folder project yang sudah diekstrak.

Struktur folder project:

```text
rfid/
├── server/
│   ├── app.py
│   ├── setup_db.py
│   ├── schema.sql
│   ├── ascon.py
│   └── templates/
│
├── firmware/
│   ├── attendance_esp32/
│       ├── attendance_esp32.ino
│       ├── config.h
│       └── ascon128.h
│
└── README.md
```

File `keys/`, `attendance.db`, `credentials.txt`, dan `secrets.h` akan dibuat otomatis saat menjalankan konfigurasi database.

---

## 3. Instalasi Software

### 3.1 Instalasi Python

1. Download Python dari [python.org](https://www.python.org/downloads/).
2. Jalankan installer.
3. Centang **Add Python to PATH**.
4. Klik Install.

Untuk memeriksa instalasi, buka Command Prompt (CMD), kemudian ketik:

```bash
py --version
```

Jika versi Python muncul, instalasi berhasil.

### 3.2 Instalasi Library Python

Buka folder `server` melalui File Explorer.

Klik kolom alamat folder, ketik `cmd`, lalu tekan Enter.

Jalankan perintah:

```bash
py -m pip install flask cryptography
```

Tunggu sampai proses instalasi selesai.

### 3.3 Instalasi Arduino IDE

1. Buka Arduino IDE.
2. Masuk ke **Tools > Board > Boards Manager**.
3. Cari dan instal **esp32 by Espressif Systems**.
4. Buka Library Manager.
5. Instal library berikut:

| Library | Keterangan |
|---|---|
| MFRC522 | Membaca kartu RFID |
| LiquidCrystal I2C | Mengontrol LCD |
| Crypto | Karya Rhys Weatherley, untuk kriptografi |

## 4. Rangkaian Hardware

Hubungkan seluruh komponen ke ESP32 sesuai tabel berikut.

### 4.1 RFID MFRC522

| Pin MFRC522 | Pin ESP32 |
|---|---|
| SDA (SS) | GPIO 5 |
| SCK | GPIO 18 |
| MOSI | GPIO 23 |
| MISO | GPIO 19 |
| RST | GPIO 27 |
| 3.3V | 3V3 |
| GND | GND |

**Penting:** MFRC522 harus menggunakan tegangan 3.3V, bukan 5V.

### 4.2 LCD 16x2 I2C

| Pin LCD | Pin ESP32 |
|---|---|
| SDA | GPIO 21 |
| SCL | GPIO 22 |
| VCC | 5V |
| GND | GND |

### 4.3 Buzzer

| Pin Buzzer | Pin ESP32 |
|---|---|
| Positif (+) | GPIO 25 |
| Negatif (-) | GND |

Periksa kembali seluruh sambungan sebelum menghubungkan ESP32 ke laptop.

---

## 5. Konfigurasi Project

### 5.1 Membuat Database

Buka CMD di dalam folder `server`.

Jalankan:

```bash
py setup_db.py
```

Program akan membuat:
- Database `attendance.db`
- Folder `keys/` berisi kunci enkripsi
- File `credentials.txt` berisi akun login
- File `secrets.h` untuk ESP32

Jika database sudah pernah dibuat dan ingin mengulang dari awal:

```bash
py setup_db.py --reset
```

**Penting:** Jalankan `setup_db.py` sebelum meng-upload program presensi ESP32 karena file `secrets.h` diperlukan oleh firmware.

Buka `credentials.txt` untuk melihat username dan password akun admin serta mahasiswa demo.

### 5.2 Konfigurasi Wi-Fi

Buka file:

`firmware/attendance_esp32/config.h`

Ubah pengaturan berikut:

```cpp
#define WIFI_SSID   "Nama_WiFi"
#define WIFI_PASS   "Password_WiFi"
#define SERVER_URL  "http://192.168.1.5:5000/api/tap"
#define DEVICE_ID   "ESP32-01"
```

Ganti:
- `WIFI_SSID` dengan nama Wi-Fi.
- `WIFI_PASS` dengan password Wi-Fi.
- `SERVER_URL` dengan alamat IP laptop.

Untuk mengetahui IP laptop:

1. Buka CMD.
2. Ketik `ipconfig`.
3. Cari bagian Wireless LAN adapter Wi-Fi.
4. Catat IPv4 Address.

Contoh: `192.168.1.5`

Gunakan alamat IP tersebut pada `SERVER_URL`, dengan port `5000` dan path `/api/tap` tetap dipertahankan.

Pastikan laptop dan ESP32 menggunakan jaringan yang sama.

---

## 6. Menjalankan Sistem

### 6.1 Menjalankan Website

Buka CMD di folder `server`, kemudian jalankan:

```bash
py app.py
```

Jika berhasil, akan muncul alamat seperti:

```text
Running on http://127.0.0.1:5000
```

Jangan tutup CMD selama website digunakan.

Buka browser dan akses:

[http://localhost:5000](http://localhost:5000)

Login menggunakan akun admin dari file `credentials.txt`.

### 6.2 Upload Program Presensi ESP32

1. Buka Arduino IDE.
2. Buka `firmware/attendance_esp32/attendance_esp32.ino`.
3. Pastikan file `secrets.h` sudah tersedia.
4. Pilih board ESP32 Dev Module dan port COM.
5. Klik Upload.
6. Buka Serial Monitor dengan baud rate 115200.

Jika berhasil, Serial Monitor akan menampilkan:

```text
WiFi OK, ESP32 IP: ...
```

LCD akan menampilkan:

```text
Tap your card
WiFi OK
```

Sistem siap digunakan.

---

## 7. Cara Menggunakan Website

### Admin

1. Login menggunakan akun `admin`.
2. Buka Dashboard.
3. Pilih kelas yang ingin dibuka.
4. Klik **Start Session**.
5. Mahasiswa dapat mulai melakukan presensi.
6. Setelah selesai, klik **End Session**.

Admin dapat:
- Melihat daftar mahasiswa.
- Melihat persentase kehadiran.
- Melihat riwayat presensi.
- Mengatur kelas mahasiswa.
- Mengelola kartu mahasiswa.

### Mahasiswa

1. Login menggunakan NIM sebagai username.
2. Gunakan password yang tersedia di `credentials.txt`.
3. Mahasiswa hanya dapat melihat data dan riwayat presensinya sendiri.

### Hasil Presensi

Setelah kartu berhasil dibaca:

- LCD menampilkan nama mahasiswa dan kelas.
- Buzzer berbunyi.
- Website memperbarui data kehadiran.
- Riwayat tap muncul pada Dashboard.

---

## 8. Troubleshooting

| Masalah | Solusi |
|---|---|
| `py is not recognized` | Instal ulang Python dan centang Add Python to PATH. |
| `No module named flask` | Jalankan `py -m pip install flask cryptography`. |
| `Missing FQBN` | Pilih ESP32 Dev Module di Arduino IDE. |
| `secrets.h: No such file` | Jalankan `py setup_db.py` terlebih dahulu. |
| LCD tidak menampilkan tulisan | Periksa kabel dan atur kontras LCD. Coba alamat I2C `0x3F` jika `0x27` tidak bekerja. |
| MFRC522 tidak membaca kartu | Periksa kabel SPI dan pastikan menggunakan tegangan 3.3V. |
| ESP32 tidak terhubung ke Wi-Fi | Periksa nama Wi-Fi, password, dan pastikan jaringan 2.4 GHz. |
| Website tidak bisa dibuka | Pastikan `py app.py` masih berjalan. |
| ESP32 tidak bisa menghubungi server | Periksa IP laptop, Wi-Fi yang digunakan, dan firewall Windows. |
| `attendance.db already exists` | Gunakan `py setup_db.py --reset` jika ingin membuat ulang database. |

---

## Catatan Penting

- Website harus tetap berjalan selama presensi berlangsung.
- Laptop dan ESP32 harus terhubung ke jaringan yang sama.
- Setiap kelas harus memiliki sesi aktif agar presensi dapat dicatat.
- ESP32 hanya menjalankan satu program dalam satu waktu. Gunakan `card_writer.ino` untuk menulis kartu dan `attendance_esp32.ino` untuk menjalankan presensi.
- Jangan membagikan folder `keys/`, file `credentials.txt`, atau `secrets.h` karena berisi informasi rahasia sistem.
- Data mahasiswa bawaan merupakan data demo fiktif.

**Sistem siap digunakan setelah seluruh langkah instalasi dan konfigurasi selesai.**
