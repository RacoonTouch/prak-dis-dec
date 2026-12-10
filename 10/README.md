# Data Terdistribusi

## A. Tujuan Praktikum

Praktikum Modul 10 membahas penerapan konsep data terdistribusi menggunakan YugabyteDB. Melalui praktikum ini, dilakukan instalasi dan konfigurasi YugabyteDB, pembuatan klaster yang terdiri dari tiga node, serta pengujian mekanisme sharding untuk memahami bagaimana data dibagi dan didistribusikan ke dalam beberapa tablet.

Praktikum ini menggunakan Windows dengan bantuan WSL (Windows Subsystem for Linux) Ubuntu 24.04 LTS. Seluruh perintah Linux dijalankan melalui terminal Ubuntu WSL, sedangkan beberapa pengelolaan WSL dilakukan melalui Windows PowerShell.

## B. Persiapan Lingkungan Praktikum

**1. Sistem Operasi yang Digunakan**

- Sistem Operasi: Windows

- Lingkungan Linux: WSL 2

- Distribusi Linux: Ubuntu 24.04 LTS

- Arsitektur: x86_64

- Database: YugabyteDB LTS

- Terminal: Ubuntu WSL dan Windows PowerShell

**2. Memperbarui Package Ubuntu**

Sebelum melakukan instalasi, package Ubuntu diperbarui agar daftar paket yang tersedia merupakan versi terbaru.

**Perintah (Ubuntu WSL):**
```
sudo apt update
```
Output:
```
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
```
**Pembahasan:**

Perintah sudo apt update digunakan untuk memperbarui daftar paket dari repositori Ubuntu. Proses ini diperlukan agar sistem dapat memperoleh informasi paket terbaru sebelum melakukan instalasi perangkat lunak tambahan.<br></br>


**3. Memeriksa Arsitektur dan Versi Ubuntu**

Perintah:
```
uname -m
lsb_release -a
```
Output:
```
x86_64

Distributor ID: Ubuntu
Description: Ubuntu 24.04 LTS
Release: 24.04
Codename: noble
```
**Pembahasan:**

Pemeriksaan ini dilakukan untuk mengetahui arsitektur prosesor dan versi sistem operasi yang digunakan. Hasil x86_64 menunjukkan bahwa sistem menggunakan arsitektur 64-bit. Ubuntu 24.04 digunakan sebagai lingkungan Linux untuk menjalankan YugabyteDB melalui WSL.<br></br>


##C. Langkah-Langkah Praktikum





























