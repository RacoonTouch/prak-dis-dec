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
**Output:**
```
Hit:1 http://archive.ubuntu.com/ubuntu resolute InRelease
Get:2 http://security.ubuntu.com/ubuntu resolute-security InRelease [137 kB]
Get:3 http://archive.ubuntu.com/ubuntu resolute-updates InRelease [137 kB]
Get:4 http://archive.ubuntu.com/ubuntu resolute-backports InRelease [137 kB]
Get:5 http://security.ubuntu.com/ubuntu resolute-security/main amd64 Packages [827 kB]
Get:6 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 Packages [987 kB]
Get:7 http://archive.ubuntu.com/ubuntu resolute-updates/main Translation-en [219 kB]
Get:8 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 Components [110 kB]
Get:9 http://archive.ubuntu.com/ubuntu resolute-updates/universe amd64 Packages [472 kB]
Get:10 http://archive.ubuntu.com/ubuntu resolute-updates/universe Translation-en [159 kB]
Get:11 http://archive.ubuntu.com/ubuntu resolute-updates/universe amd64 Components [208 kB]
Get:12 http://archive.ubuntu.com/ubuntu resolute-updates/restricted amd64 Packages [707 kB]
Get:13 http://security.ubuntu.com/ubuntu resolute-security/main Translation-en [181 kB]
Get:14 http://archive.ubuntu.com/ubuntu resolute-updates/restricted Translation-en [145 kB]
Get:15 http://archive.ubuntu.com/ubuntu resolute-updates/multiverse amd64 Packages [18.5 kB]
Get:16 http://archive.ubuntu.com/ubuntu resolute-updates/multiverse Translation-en [2512 B]
Get:17 http://archive.ubuntu.com/ubuntu resolute-backports/universe amd64 Components [1056 B]
Get:18 http://security.ubuntu.com/ubuntu resolute-security/main amd64 Components [46.7 kB]
Get:19 http://security.ubuntu.com/ubuntu resolute-security/universe amd64 Packages [285 kB]
Get:20 http://security.ubuntu.com/ubuntu resolute-security/universe Translation-en [102 kB]
Get:21 http://security.ubuntu.com/ubuntu resolute-security/universe amd64 Components [62.7 kB]
Get:22 http://security.ubuntu.com/ubuntu resolute-security/restricted amd64 Packages [675 kB]
Get:23 http://security.ubuntu.com/ubuntu resolute-security/restricted Translation-en [141 kB]
Get:24 http://security.ubuntu.com/ubuntu resolute-security/multiverse amd64 Packages [28.6 kB]
Get:25 http://security.ubuntu.com/ubuntu resolute-security/multiverse Translation-en [4024 B]
Fetched 5794 kB in 4s (1371 kB/s)
199 packages can be upgraded. Run 'apt list --upgradable' to see them.
```
**Pembahasan:**

Perintah sudo apt update digunakan untuk memperbarui daftar paket dari repositori Ubuntu. Proses ini diperlukan agar sistem dapat memperoleh informasi paket terbaru sebelum melakukan instalasi perangkat lunak tambahan.<br></br>

**3. Memeriksa Arsitektur dan Versi Ubuntu**

**Perintah:**
```
uname -m
lsb_release -a
```
**Output:**
```
x86_64

Distributor ID: Ubuntu
Description: Ubuntu 24.04 LTS
Release: 24.04
Codename: noble
```
**Pembahasan:**

Pemeriksaan ini dilakukan untuk mengetahui arsitektur prosesor dan versi sistem operasi yang digunakan. Hasil x86_64 menunjukkan bahwa sistem menggunakan arsitektur 64-bit. Ubuntu 24.04 digunakan sebagai lingkungan Linux untuk menjalankan YugabyteDB melalui WSL.<br></br>


## C. Langkah-Langkah Praktikum

**0. Pengantar**

YugabyteDB merupakan database terdistribusi yang digunakan untuk mengelola data dengan dukungan skalabilitas dan high availability. Sistem ini memungkinkan data disimpan dan dikelola melalui beberapa node dalam satu klaster.

Pada praktikum ini digunakan YugabyteDB versi LTS (Long-Term Support) karena lebih mengutamakan kestabilan dan dukungan jangka panjang dibandingkan versi STS (Short-Term Support).

Halaman mengunduh YugaByte:

https://download.yugabyte.com/

Pilih konfigurasi ini:

Sistem Operasi: Linux

Arsitektur: x86_64

Versi: LTS

**sumber link:**
```
wget https://software.yugabyte.com/releases/2026.1.3.2/yugabyte-2026.1.3.2-b1-linux-x86_64.tar.gz
echo "$(curl -L https://software.yugabyte.com/releases/2026.1.3.2/yugabyte-2026.1.3.2-b1-linux-x86_64.tar.gz.sha) *yugabyte-2026.1.3.2-b1-linux-x86_64.tar.gz" | shasum --check && \
tar xvfz yugabyte-2026.1.3.2-b1-linux-x86_64.tar.gz && cd yugabyte-2026.1.3.2/
./bin/post_install.sh
./bin/yugabyted start
```

**1. Instalasi YugabyteDB**

**1.1 Menyiapkan Direktori Instalasi**

Direktori khusus dibuat untuk menyimpan file YugabyteDB agar susunan instalasi lebih teratur.

**Perintah (Ubuntu WSL):**
```
mkdir -p ~/software/dbms
cd ~/software/dbms
pwd
```
**Output :**
```
/home/user/software/dbms
```
**Pembahasan:**

Perintah mkdir -p digunakan untuk membuat direktori penyimpanan YugabyteDB. Selanjutnya, perintah cd digunakan untuk masuk ke direktori tersebut, sedangkan pwd berfungsi menampilkan lokasi direktori kerja yang sedang digunakan.<br></br>

**1.2 Mengunduh YugabyteDB**

Unduh paket YugabyteDB versi LTS untuk Linux x86_64. Versi yang digunakan pada contoh modul adalah 2025.2.3.0.

**Perintah:**
```
wget https://software.yugabyte.com/releases/2025.2.3.0/yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
```
Periksa file yang berhasil diunduh:
```
ls -lh
```
**Output :**
```
yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
```
**Pembahasan:**

Perintah wget digunakan untuk mengunduh paket instalasi YugabyteDB dari server resminya. Setelah proses unduhan selesai, perintah ls -lh digunakan untuk memeriksa keberadaan file sekaligus menampilkan informasi ukuran file yang telah diunduh.<br></br>

**1.3 Mengekstrak File**

Setelah proses unduhan selesai, arsip diekstrak menggunakan perintah berikut:
```
tar -xvf yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
```
Memeriksa hasil ekstraksi:
```
ls
```
**Output :**
```
yugabyte-2025.2.3.0
yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
```
**Pembahasan:**

Perintah tar -xvf digunakan untuk mengekstrak file arsip YugabyteDB yang sebelumnya telah diunduh. Hasil ekstraksi menghasilkan direktori baru yang berisi komponen dan file yang diperlukan untuk menjalankan YugabyteDB.<br></br>

**1.4 Memindahkan Direktori Instalasi**

Direktori hasil ekstraksi dipindahkan ke lokasi instalasi yang sudah disiapkan.
```
mv yugabyte-2025.2.3.0 ~/software/dbms/
```
Memeriksa direktori tujuan:
```
ls ~/software/dbms/
```
**Pembahasan:**

Perintah mv digunakan untuk memindahkan direktori hasil ekstraksi ke lokasi penyimpanan yang telah ditentukan. Pemindahan ini bertujuan agar seluruh komponen YugabyteDB tersimpan dalam satu direktori khusus sehingga lebih mudah dikelola.<br></br>

**1.5 Membuat Symbolic Link**

Symbolic link dibuat agar direktori YugabyteDB dapat dipanggil menggunakan nama yang lebih sederhana.
```
cd ~/software/dbms
ln -s yugabyte-2025.2.3.0 yugabytedb
```
Memeriksa hasil:
```
ls -la
```
**Output :**
```
yugabytedb -> yugabyte-2025.2.3.0
```
**Pembahasan:**

Perintah ln -s digunakan untuk membuat symbolic link yang menghubungkan nama direktori yugabytedb dengan direktori instalasi aslinya. Dengan adanya symbolic link, pemanggilan direktori menjadi lebih sederhana tanpa perlu mengetikkan nama direktori versi secara lengkap.<br></br>

**1.6 Menjalankan post_install.sh**

Setelah direktori instalasi siap, jalankan script konfigurasi bawaan YugabyteDB.
```
cd ~/software/dbms/yugabytedb
./bin/post_install.sh
```
**Output :**
```
HMAC : Pass
SHA1 : Pass
SHA2 : Pass
SHA3 : Pass
...
INSTALL PASSED
```
**Pembahasan:**

Script post_install.sh digunakan untuk melakukan pemeriksaan dan konfigurasi awal terhadap komponen YugabyteDB. Hasil INSTALL PASSED menunjukkan bahwa pemeriksaan instalasi berhasil diselesaikan dan komponen yang diperlukan telah melalui proses pemeriksaan tersebut.<br></br>

**1.7 Mengatur ulimit**

YugabyteDB membutuhkan batas sumber daya sistem yang memadai agar dapat mengelola file dan proses database.

Buka file konfigurasi:
```
sudo nano /etc/security/limits.conf
```
Tambahkan konfigurasi berikut pada bagian akhir file:
```
*    -    core         unlimited
*    -    data         unlimited
*    -    fsize        unlimited
*    -    sigpending   119934
*    -    memlock      64
*    -    rss          unlimited
*    -    nofile       1048576
*    -    msgqueue     819200
*    -    stack        8192
*    -    cpu          unlimited
*    -    nproc        12000
*    -    locks        unlimited
```
Simpan file dengan langkah berikut:

- Tekan Ctrl + O.

- Tekan Enter.

- Tekan Ctrl + X.

Memeriksa batas file pada shell:
```
ulimit -n
```
Catatan Windows/WSL:

Setelah mengubah konfigurasi, WSL dapat dimulai ulang melalui Windows PowerShell:
```
wsl --shutdown
```
Kemudian buka kembali Ubuntu 24.04. Periksa kembali nilai ulimit karena penerapan konfigurasi dapat bergantung pada sesi login dan konfigurasi PAM WSL.

**Pembahasan:**

Konfigurasi ulimit digunakan untuk mengatur batas sumber daya yang dapat digunakan oleh proses database, seperti jumlah file yang dapat dibuka dan jumlah proses yang berjalan. Pengaturan ini diperlukan agar YugabyteDB memiliki kapasitas sistem yang memadai ketika menjalankan berbagai proses database. Pada lingkungan WSL, penerapan konfigurasi perlu diperiksa kembali setelah sistem dimulai ulang karena mekanisme pengaturan batas sumber daya dapat berbeda dengan Linux yang berjalan secara langsung.

**1.8 Membuat File Environment Variables**

Environment variables digunakan agar perintah YugabyteDB dapat dipanggil tanpa harus selalu menuliskan lokasi direktori secara lengkap.

Buka file konfigurasi:
```
nano ~/.bashrc
```
Tambahkan baris berikut pada bagian akhir file:
```
export PATH="$HOME/software/dbms/yugabytedb/bin:$HOME/software/dbms/yugabytedb/postgres/bin:$HOME/software/dbms/yugabytedb/tools:$PATH"
```
Simpan file, kemudian aktifkan konfigurasi:
```
source ~/.bashrc
```
Periksa apakah perintah sudah dikenali:
```
yugabyted --help
```
**Output :**

<img width="1884" height="775" alt="2" src="https://github.com/user-attachments/assets/393a0e54-41c5-42ce-81dd-8ed1734ce7a3" />

Jika informasi bantuan YugabyteDB muncul, konfigurasi PATH berhasil diterapkan.

**Pembahasan:**

Environment variables digunakan untuk mengatur lokasi direktori yang berisi executable YugabyteDB agar dapat dipanggil langsung melalui terminal. Perintah source ~/.bashrc berfungsi menerapkan perubahan konfigurasi tanpa harus menutup terminal. Selanjutnya, yugabyted --help digunakan untuk memastikan bahwa perintah YugabyteDB sudah dikenali oleh sistem.<br></br>

**2. Membuat Klaster YugabyteDB**

Klaster yang dibuat pada praktikum ini terdiri dari tiga node. Setiap node memiliki direktori penyimpanan masing-masing di dalam folder ~/var/.

**2.1 Membuat Node 1**

Node pertama berfungsi sebagai node awal pembentuk klaster.

Perintah:
```
./bin/yugabyted start \
--advertise_address=127.0.0.1 \
--base_dir=${HOME}/var/node1 \
--cloud_location=aws.us-east-2.us-east-2a
```
**Output :**
```
System checks
YugabyteDB Started
UI ready
Data placement constraint successfully verified
```
Periksa status node pertama:
```
./bin/yugabyted status --base_dir=${HOME}/var/node1
```
Output penting:
```
Status          : Running
YSQL Status     : Ready
Replication Factor : 1
```
**Pembahasan:**

Node pertama dijalankan sebagai bagian awal pembentukan klaster YugabyteDB. Parameter advertise_address digunakan untuk menentukan alamat yang digunakan node, sedangkan base_dir menentukan lokasi penyimpanan data dan konfigurasi node. Parameter cloud_location digunakan untuk menentukan lokasi zona node dalam klaster.<br></br>

**2.2 Membuat Node 2**

Node kedua bergabung dengan klaster yang sudah dibentuk oleh node pertama.

Perintah:
```
./bin/yugabyted start \
--advertise_address=127.0.0.2 \
--base_dir=${HOME}/var/node2 \
--cloud_location=aws.us-east-2.us-east-2b \
--join 127.0.0.1
```
Periksa status:
```
./bin/yugabyted status --base_dir=${HOME}/var/node2
```
**Output :**
```
Status             : Running
YSQL Status        : Ready
Replication Factor : 1
```
**Pembahasan:**

Node kedua dijalankan dengan direktori penyimpanan dan alamat yang berbeda dari node pertama. Parameter --join 127.0.0.1 digunakan agar node kedua bergabung dengan klaster melalui alamat node pertama. Setelah proses berhasil, node kedua menjadi bagian dari klaster yang sama.<br></br>

**2.3 Membuat Node 3**

Node ketiga juga bergabung dengan klaster melalui alamat node pertama.

Perintah:
```
./bin/yugabyted start \
--advertise_address=127.0.0.3 \
--base_dir=${HOME}/var/node3 \
--cloud_location=aws.us-east-2.us-east-2c \
--join 127.0.0.1
```
Periksa status:
```
./bin/yugabyted status --base_dir=${HOME}/var/node3
```
**Output :**
```
Status             : Running
YSQL Status        : Ready
Replication Factor : 3
```
**Pembahasan:**

Node ketiga dijalankan menggunakan konfigurasi yang serupa dengan node kedua, tetapi menggunakan alamat dan direktori penyimpanan tersendiri. Melalui parameter --join, node ketiga bergabung ke dalam klaster yang telah dibentuk sebelumnya. Setelah ketiga node berjalan, klaster memiliki tiga node yang saling terhubung.<br></br>

**2.4 Mengatur Data Placement**

Setelah ketiga node berhasil bergabung, konfigurasi data placement dilakukan untuk menentukan toleransi kegagalan berdasarkan zona.

Perintah:
```
./bin/yugabyted configure data_placement \
--base_dir=${HOME}/var/node1 \
--fault_tolerance=zone
```
**Output :**
```
Status         : Configuration successful.
Fault Tolerance: Primary Cluster can survive at most any 1 availability zone failure
```
**Pembahasan:**

Konfigurasi tersebut mengatur penempatan data berdasarkan zona. Dengan tiga node yang ditempatkan pada zona berbeda, klaster dapat memiliki toleransi terhadap kegagalan satu zona sesuai konfigurasi fault tolerance. Pengaturan ini membantu menjaga ketersediaan data ketika terjadi gangguan pada salah satu zona.<br></br>

**2.5 Memeriksa Dashboard YugabyteDB**

Setelah klaster aktif, dashboard YugabyteDB dapat dibuka melalui browser Windows.

Alamat:
```
http://localhost:15433
```
Dashboard digunakan untuk melihat:

- Informasi universe atau klaster.

- Jumlah node yang aktif.

- Status node.

- Informasi tablet.

- Aktivitas database.

- Performa sistem.

**Output :**

<img width="1596" height="730" alt="3" src="https://github.com/user-attachments/assets/5351d525-d630-46cf-bf09-1ea0513960ed" />

**Pembahasan:**

Dashboard YugabyteDB digunakan untuk memantau kondisi klaster melalui tampilan antarmuka berbasis web. Informasi yang ditampilkan meliputi jumlah node, status masing-masing node, dan informasi tablet yang digunakan untuk menyimpan data. Melalui dashboard ini, kondisi klaster dapat diperiksa tanpa harus selalu menggunakan perintah melalui terminal.<br></br>

**3. Sharding**

Sharding merupakan proses pembagian data tabel menjadi beberapa bagian yang disebut tablet. Pembagian ini memungkinkan data didistribusikan ke beberapa node dalam klaster.

YugabyteDB menyediakan dua mekanisme sharding, yaitu Range Sharding dan Hash Sharding.

**3.1 Mengakses YSQL Shell**

Untuk menjalankan perintah SQL, masuk ke YSQL shell.

Perintah:
```
./bin/ysqlsh -h 127.0.0.1 -U yugabyte -d yugabyte
```
Jika berhasil, akan muncul prompt:
```
yte -d yugabyte
ysqlsh (15.12-YB-2026.1.3.2-b0)
Type "help" for help.

yugabyte=#
```
**Pembahasan:**

Perintah ysqlsh digunakan untuk mengakses antarmuka SQL milik YugabyteDB. Parameter -h menentukan alamat host database, -U menentukan pengguna yang digunakan, sedangkan -d menentukan database tujuan. Setelah berhasil terhubung, perintah SQL dapat dijalankan melalui terminal.<br></br>

**3.2 Range Sharding**

Range Sharding membagi data berdasarkan rentang nilai primary key. Data yang memiliki nilai berdekatan dapat ditempatkan pada tablet yang sama.

**3.2.1 Membuat Tabel user_range**
```
CREATE TABLE user_range (
    id INT,
    name VARCHAR(50),
    PRIMARY KEY (id ASC)
);
```
**Status output :**
```
CREATE TABLE
```
**Pembahasan:**

Perintah CREATE TABLE digunakan untuk membuat tabel bernama user_range dengan dua kolom, yaitu id dan name. Kolom id ditetapkan sebagai primary key dengan urutan ascending sehingga pembagian data menggunakan pendekatan rentang nilai.<br></br>

**3.2.2 Memasukkan Data**
```
INSERT INTO user_range VALUES
(1, 'user range 1'),
(2, 'user range 2'),
(3, 'user range 3'),
(4, 'user range 4'),
(5, 'user range 5'),
(6, 'user range 6');
```
**Status output :**
```
INSERT 0 6
```
**Pembahasan:**

Perintah INSERT INTO digunakan untuk memasukkan enam baris data ke dalam tabel user_range. Setiap baris memiliki nilai ID dan nama pengguna yang berbeda. Data tersebut digunakan sebagai bahan pengujian untuk melihat bagaimana database membaca data menggunakan metode Range Sharding.<br></br>

**3.2.3 Menampilkan Data**
```
SELECT * FROM user_range;
```
**Output :**
```
 id |     name
----+--------------
  1 | user range 1
  2 | user range 2
  3 | user range 3
  4 | user range 4
  5 | user range 5
  6 | user range 6
(6 rows)
```
**Pembahasan:**

Perintah SELECT * digunakan untuk menampilkan seluruh kolom dan baris yang terdapat pada tabel user_range. Hasilnya memperlihatkan enam data pengguna yang sebelumnya telah dimasukkan. Tahap ini memastikan bahwa proses pembuatan tabel dan pemasukan data berhasil dilakukan.<br></br>

**3.2.4 Membuat Tabel dengan SPLIT**

Untuk membagi tabel menjadi beberapa tablet sejak awal, gunakan perintah SPLIT AT VALUES.
```
CREATE TABLE users (
    user_id INT,
    username VARCHAR,
    PRIMARY KEY (user_id ASC)
) SPLIT AT VALUES ((3), (6), (9));
```
Masukkan beberapa data:
```
INSERT INTO users VALUES
(1, 'user 1'),
(2, 'user 2'),
(3, 'user 3'),
(4, 'user 4'),
(5, 'user 5'),
(6, 'user 6');
```
Periksa jumlah tablet:
```
SELECT * FROM yb_table_properties('users'::regclass);
```
**Output :**
```
 num_tablets | num_hash_key_columns | is_colocated | tablegroup_oid | colocation
_id
-------------+----------------------+--------------+----------------+-----------
----
           4 |                    0 | f            |                |

(1 row)
```
Pembagian tablet berdasarkan nilai primary key secara konseptual adalah:

- Tablet 1: rentang ID sebelum 3.

- Tablet 2: rentang ID mulai 3 hingga sebelum 6.

- Tablet 3: rentang ID mulai 6 hingga sebelum 9.

- Tablet 4: rentang ID mulai 9 dan seterusnya.

**Pembahasan:**

Perintah SPLIT AT VALUES digunakan untuk menentukan batas pembagian data berdasarkan nilai primary key. Pada contoh ini, pembagian dilakukan menggunakan tiga titik pemisah, yaitu 3, 6, dan 9. Ketiga titik tersebut menghasilkan empat rentang tablet. Selanjutnya, fungsi yb_table_properties() digunakan untuk memeriksa informasi properti tabel, termasuk jumlah tablet yang terbentuk.<br></br>

**3.2.5 Pengujian EXPLAIN untuk Semua Data**
```
EXPLAIN (ANALYZE, DIST, COSTS OFF)
SELECT * FROM user_range;
```
**Output :**
```
                            QUERY PLAN
------------------------------------------------------------------
 Seq Scan on user_range (actual time=2.715..2.725 rows=6 loops=1)
   Storage Table Read Requests: 1
   Storage Table Read Execution Time: 2.552 ms
   Storage Table Read Ops: 1
   Storage Table Rows Scanned: 6
 Planning Time: 0.041 ms
 Execution Time: 2.921 ms
 Storage Read Requests: 1
 Storage Read Execution Time: 2.552 ms
 Storage Read Ops: 1
 Storage Rows Scanned: 6
 Catalog Read Requests: 0
 Catalog Read Ops: 0
 Catalog Write Requests: 0
 Storage Write Requests: 0
 Storage Flush Requests: 0
 Storage Execution Time: 2.552 ms
 Peak Memory Usage: 64 kB
(18 rows)
```
**Pembahasan:**

Query tersebut digunakan untuk membaca seluruh data yang terdapat pada tabel. Karena tidak terdapat kondisi penyaringan, seluruh baris harus dibaca oleh database. Informasi EXPLAIN digunakan untuk mengetahui jumlah permintaan pembacaan, waktu eksekusi, serta jumlah baris yang diperiksa selama proses pengambilan data.<br></br>

**3.2.6 Pengujian EXPLAIN untuk Satu Baris**
```
EXPLAIN (ANALYZE, DIST, COSTS OFF)
SELECT * FROM user_range WHERE id = 1;
```
**Output :**
```
                                       QUERY PLAN

--------------------------------------------------------------------------------
----------
 Index Scan using user_range_pkey on user_range (actual time=0.783..0.787 rows=1
 loops=1)
   Index Cond: (id = 1)
   Storage Table Read Requests: 1
   Storage Table Read Execution Time: 0.624 ms
   Storage Table Read Ops: 1
   Storage Table Rows Scanned: 1
 Planning Time: 2.320 ms
 Execution Time: 0.869 ms
 Storage Read Requests: 1
 Storage Read Execution Time: 0.624 ms
 Storage Read Ops: 1
 Storage Rows Scanned: 1
 Catalog Read Requests: 4
 Catalog Read Execution Time: 6.063 ms
 Catalog Read Ops: 4
 Catalog Write Requests: 0
 Storage Write Requests: 0
 Storage Flush Requests: 0
 Storage Execution Time: 6.686 ms
 Peak Memory Usage: 64 kB
(20 rows)
```
**Pembahasan:**

Query ini digunakan untuk mengambil satu baris berdasarkan nilai primary key. Database dapat mengarahkan pencarian menuju data yang sesuai dengan nilai ID yang diberikan. Hasil pengujian dapat digunakan untuk melihat jumlah operasi pembacaan yang diperlukan ketika hanya satu baris data diminta.<br></br>

**3.2.7 Pengujian EXPLAIN untuk Data Berdasarkan Range**
```
EXPLAIN (ANALYZE, DIST, COSTS OFF)
SELECT * FROM user_range
WHERE id > 2 AND id < 6;
```
**Output :**
```
                                        QUERY PLAN

--------------------------------------------------------------------------------
----------
 Index Scan using user_range_pkey on user_range (actual time=1.021..1.025 rows=3
 loops=1)
   Index Cond: ((id > 2) AND (id < 6))
   Storage Table Read Requests: 1
   Storage Table Read Execution Time: 0.604 ms
   Storage Table Read Ops: 1
   Storage Table Rows Scanned: 3
 Planning Time: 1.097 ms
 Execution Time: 1.110 ms
 Storage Read Requests: 1
 Storage Read Execution Time: 0.604 ms
 Storage Read Ops: 1
 Storage Rows Scanned: 3
 Catalog Read Requests: 7
 Catalog Read Execution Time: 6.289 ms
 Catalog Read Ops: 7
 Catalog Write Requests: 0
 Storage Write Requests: 0
 Storage Flush Requests: 0
 Storage Execution Time: 6.893 ms
 Peak Memory Usage: 64 kB
(20 rows)
```
**Pembahasan:**

Query tersebut mengambil data dengan rentang ID lebih dari 2 dan kurang dari 6. Hasil yang diharapkan adalah data dengan ID 3, 4, dan 5. Range Sharding memungkinkan database memanfaatkan urutan primary key untuk mengarahkan pembacaan ke rentang data yang sesuai dengan kondisi pencarian.<br></br>

**3.2.8 Kesimpulan Range Sharding**

Berdasarkan hasil pengujian EXPLAIN:

- Query seluruh data membaca semua baris dalam tabel.

- Query berdasarkan satu ID mencari baris yang sesuai dengan nilai primary key.

- Query berdasarkan rentang ID mengambil data yang memenuhi kondisi pencarian.

Range Sharding cocok digunakan ketika aplikasi sering melakukan pencarian data berdasarkan rentang nilai tertentu, seperti tanggal, nomor urut, atau ID.

**Pembahasan:**

Berdasarkan pengujian yang dilakukan, Range Sharding memanfaatkan urutan nilai primary key dalam membagi dan mengakses data. Hal tersebut membuat metode ini sesuai untuk kebutuhan pencarian berdasarkan rentang tertentu. Penggunaan EXPLAIN membantu memperlihatkan bagaimana database melakukan pembacaan data pada setiap jenis query sehingga perbedaan kebutuhan operasi dapat diamati.<br></br>

**3.3 Hash Sharding**

Hash Sharding merupakan metode pembagian data berdasarkan hasil perhitungan hash dari primary key. Berbeda dengan Range Sharding, data tidak ditempatkan berdasarkan urutan nilai primary key.

**3.3.1 Membuat Tabel user_hash**
```
CREATE TABLE user_hash (
    id INT,
    name VARCHAR(50),
    PRIMARY KEY (id HASH)
);
```
**Pembahasan:**

Perintah tersebut digunakan untuk membuat tabel user_hash dengan kolom id dan name. Berbeda dengan tabel sebelumnya, primary key pada tabel ini menggunakan metode HASH. Dengan demikian, pembagian data dilakukan berdasarkan hasil perhitungan hash dari nilai primary key.<br></br>

**3.3.2 Memasukkan Data**
```
INSERT INTO user_hash VALUES
(1, 'user hash 1'),
(2, 'user hash 2'),
(3, 'user hash 3'),
(4, 'user hash 4'),
(5, 'user hash 5'),
(6, 'user hash 6');
```
**Pembahasan:**

Perintah INSERT INTO digunakan untuk memasukkan enam data pengguna ke dalam tabel user_hash. Data yang dimasukkan memiliki nilai ID dan nama yang berbeda. Data tersebut digunakan untuk menguji proses pembacaan menggunakan mekanisme Hash Sharding.<br></br>

**3.3.3 Menampilkan Data**
```
SELECT * FROM user_hash;
```
Output yang diharapkan:
```
 id |     name
----+--------------
  1 | user hash 1
  2 | user hash 2
  3 | user hash 3
  4 | user hash 4
  5 | user hash 5
  6 | user hash 6
(6 rows)
```
**Pembahasan:**

Perintah SELECT * digunakan untuk menampilkan seluruh data yang telah dimasukkan ke dalam tabel user_hash. Hasilnya menunjukkan bahwa keenam data berhasil tersimpan dan dapat ditampilkan kembali. Tahap ini menjadi dasar untuk melakukan pengujian query menggunakan EXPLAIN.<br></br>

**3.3.4 Pengujian EXPLAIN untuk Semua Data**
```
EXPLAIN (ANALYZE, DIST, COSTS OFF)
SELECT * FROM user_hash;
```
**Output :**
```
                           QUERY PLAN
-----------------------------------------------------------------
 Seq Scan on user_hash (actual time=1.198..1.204 rows=6 loops=1)
   Storage Table Read Requests: 1
   Storage Table Read Execution Time: 0.948 ms
   Storage Table Read Ops: 1
   Storage Table Rows Scanned: 6
 Planning Time: 0.039 ms
 Execution Time: 1.277 ms
 Storage Read Requests: 1
 Storage Read Execution Time: 0.948 ms
 Storage Read Ops: 1
 Storage Rows Scanned: 6
 Catalog Read Requests: 0
 Catalog Read Ops: 0
 Catalog Write Requests: 0
 Storage Write Requests: 0
 Storage Flush Requests: 0
 Storage Execution Time: 0.948 ms
 Peak Memory Usage: 64 kB
(18 rows)
```
**Pembahasan:**

Query ini membaca seluruh data yang terdapat dalam tabel. Karena tidak terdapat kondisi pencarian, database perlu mengambil seluruh baris yang tersedia. Informasi EXPLAIN digunakan untuk mengetahui bagaimana proses pembacaan dilakukan pada tabel yang menggunakan Hash Sharding.<br></br>

**3.3.5 Pengujian EXPLAIN untuk Satu Baris**
```
EXPLAIN (ANALYZE, DIST, COSTS OFF)
SELECT * FROM user_hash WHERE id = 1;
```
**Output :**
```
                                       QUERY PLAN

--------------------------------------------------------------------------------
--------
 Index Scan using user_hash_pkey on user_hash (actual time=1.936..1.946 rows=1 l
oops=1)
   Index Cond: (id = 1)
   Storage Table Read Requests: 1
   Storage Table Read Execution Time: 1.217 ms
   Storage Table Read Ops: 1
   Storage Table Rows Scanned: 1
 Planning Time: 0.075 ms
 Execution Time: 2.027 ms
 Storage Read Requests: 1
 Storage Read Execution Time: 1.217 ms
 Storage Read Ops: 1
 Storage Rows Scanned: 1
 Catalog Read Requests: 0
 Catalog Read Ops: 0
 Catalog Write Requests: 0
 Storage Write Requests: 0
 Storage Flush Requests: 0
 Storage Execution Time: 1.217 ms
 Peak Memory Usage: 64 kB
(19 rows)
```
**Pembahasan:**

Pencarian berdasarkan satu nilai primary key dapat diarahkan menuju tablet yang menyimpan data tersebut melalui hasil perhitungan hash. Dengan demikian, database dapat melakukan pencarian terhadap nilai ID tertentu tanpa harus membaca seluruh isi tabel.<br></br>

**3.3.6 Pengujian EXPLAIN untuk Data Berdasarkan Range**
```
EXPLAIN (ANALYZE, DIST, COSTS OFF)
SELECT * FROM user_hash
WHERE id > 2 AND id < 6;
```
**Output :**
```
                           QUERY PLAN
-----------------------------------------------------------------
 Seq Scan on user_hash (actual time=5.050..5.056 rows=3 loops=1)
   Storage Filter: ((id > 2) AND (id < 6))
   Storage Table Read Requests: 1
   Storage Table Read Execution Time: 4.776 ms
   Storage Table Read Ops: 1
   Storage Table Rows Scanned: 6
 Planning Time: 0.081 ms
 Execution Time: 5.131 ms
 Storage Read Requests: 1
 Storage Read Execution Time: 4.776 ms
 Storage Read Ops: 1
 Storage Rows Scanned: 6
 Catalog Read Requests: 0
 Catalog Read Ops: 0
 Catalog Write Requests: 0
 Storage Write Requests: 0
 Storage Flush Requests: 0
 Storage Execution Time: 4.776 ms
 Peak Memory Usage: 72 kB
(19 rows)
```
**Pembahasan:**

Query ini digunakan untuk mengambil data dengan ID 3, 4, dan 5. Namun, karena Hash Sharding mendistribusikan data berdasarkan hasil hash, urutan ID tidak menjadi dasar pembagian tablet. Akibatnya, pencarian berdasarkan rentang dapat memerlukan pemeriksaan pada beberapa bagian penyimpanan data.<br></br>

**3.3.7 Kesimpulan Hash Sharding**

Berdasarkan hasil pengujian EXPLAIN:

- Query seluruh data membaca seluruh baris dan dapat melibatkan sejumlah tablet dalam klaster.

- Query berdasarkan satu ID dapat diarahkan menuju lokasi data berdasarkan nilai hash primary key.

- Query berdasarkan rentang dapat memerlukan pembacaan pada beberapa bagian data karena pembagian tidak mengikuti urutan ID.

Hash Sharding lebih sesuai untuk pencarian berdasarkan nilai primary key tertentu, sedangkan Range Sharding lebih sesuai untuk pencarian berdasarkan rentang data.

**Pembahasan:**

Hasil pengujian menunjukkan bahwa Hash Sharding mempunyai pola pembagian data yang berbeda dari Range Sharding. Pembagian berdasarkan hash membuat data tersebar tanpa mempertahankan urutan nilai primary key. Metode ini sesuai untuk pencarian berdasarkan nilai kunci tertentu, tetapi kurang optimal untuk pencarian berdasarkan rentang. Oleh karena itu, pemilihan metode sharding perlu disesuaikan dengan pola query yang digunakan oleh aplikasi.<br></br>


**4. Shutdown YugabyteDB**

Setelah seluruh pengujian selesai, setiap node harus dihentikan agar proses database tidak terus berjalan di latar belakang.

Penghentian dilakukan dengan menentukan lokasi base_dir masing-masing node. Sebelum menghentikan 3 Node, jika masih berada dalam YSQL shell bukan Ubuntu maka jalankan perintah ini

Stop YSQL:
```
\q
```
setelah itu baru hentikan Node yang berjalan.

Menghentikan Node 3:
```
./bin/yugabyted stop --base_dir=${HOME}/var/node3
```
Menghentikan Node 2:
```
./bin/yugabyted stop --base_dir=${HOME}/var/node2
```
Menghentikan Node 1:
```
./bin/yugabyted stop --base_dir=${HOME}/var/node1
```
**Output :**
```
Stopped yugabyted using config ...
```
akan seperti ini secara lengkapnya dalam kutip (ditampilan terminal diri):
```
Stopped yugabyted using config /home/racoon21_touch/var/node1/conf/yugabyted.conf
```
**Pembahasan:**

Perintah yugabyted stop digunakan untuk menghentikan layanan YugabyteDB pada node tertentu. Penghentian dilakukan dari node 3, node 2, kemudian node 1 agar seluruh layanan klaster dapat dihentikan dengan teratur. Parameter base_dir memastikan bahwa proses penghentian diarahkan ke direktori node yang sesuai.<br></br>


## D. Tugas

<h3>Sertifikat YugabyteDB</h3>

Berikut merupakan sertifikat yang diperoleh setelah menyelesaikan
program pembelajaran dan sertifikasi YugabyteDB University.
```
*belum ada*
```
## E. Kesimpulan

Praktikum Modul 10 memberikan pemahaman mengenai penerapan database terdistribusi menggunakan YugabyteDB. Proses praktikum dimulai dengan instalasi dan konfigurasi perangkat lunak, kemudian dilanjutkan dengan pembuatan klaster yang terdiri dari tiga node. Setiap node memiliki direktori penyimpanan dan alamat yang berbeda, tetapi tetap tergabung dalam satu klaster.

Pengujian sharding menunjukkan bahwa Range Sharding dan Hash Sharding memiliki cara pembagian data yang berbeda. Range Sharding mengelompokkan data berdasarkan rentang primary key sehingga lebih sesuai untuk pencarian berdasarkan urutan atau rentang tertentu. Sementara itu, Hash Sharding membagi data berdasarkan nilai hash sehingga lebih sesuai untuk pencarian berdasarkan primary key tertentu. Melalui pengujian EXPLAIN, perbedaan pola pembacaan data dari kedua metode tersebut dapat diamati.

Dengan demikian, praktikum ini memperlihatkan bagaimana YugabyteDB mengelola penyimpanan data melalui beberapa node dan tablet untuk mendukung skalabilitas serta ketersediaan data pada sistem terdistribusi.




















