# Sistem Terdesentralisasi, Blockchain dan Web 3.0

## A. Tujuan Praktikum

Praktikum Modul 11 membahas pengenalan sistem terdesentralisasi, teknologi blockchain, dan konsep Web 3.0. Praktikum ini bertujuan untuk memahami hubungan antara ketiga konsep tersebut serta mengetahui bagaimana blockchain bekerja dalam menyimpan dan menghubungkan data menggunakan fungsi hash.

Pada praktikum ini dilakukan percobaan pembuatan hash menggunakan algoritma SHA-256, pembuatan blockchain sederhana menggunakan bahasa pemrograman Python, serta pengenalan Ethereum dan wallet MetaMask. Selain itu, dibahas beberapa istilah dalam ekosistem Web 3.0, seperti DApps, NFT, DEX, Tokenization, dan Stablecoins.

## B. Persiapan Lingkungan Praktikum

### 1. Sistem Operasi dan Perangkat yang Digunakan

Lingkungan praktikum yang digunakan adalah sebagai berikut:

- Sistem Operasi: Windows
- Lingkungan Linux: WSL 2
- Distribusi Linux: Ubuntu 24.04 LTS
- Bahasa Pemrograman: Python 3
- Editor Kode: Visual Studio Code atau editor teks lainnya
- Browser: Browser yang tersedia pada Windows
- Teknologi: Blockchain dan Ethereum
<br></br>

### 2. Memeriksa Instalasi Python

Sebelum menjalankan program blockchain, perlu dipastikan bahwa Python sudah tersedia pada Ubuntu WSL.

Perintah:

```
python3 --version
```

Output:

```
Python 3.14.4
```

Versi yang muncul dapat berbeda tergantung instalasi Python pada sistem.

**Pembahasan:**

Perintah python3 --version digunakan untuk memeriksa versi Python yang terpasang pada sistem. Python diperlukan untuk menjalankan program blockchain sederhana pada praktikum ini. Program yang digunakan memanfaatkan beberapa modul bawaan Python, sehingga tidak memerlukan instalasi library tambahan.<br></br>


## C. Langkah-Langkah Praktikum

### 0. Pengantar Sistem Terdesentralisasi, Blockchain, dan Web 3.0

Sistem terdesentralisasi merupakan arsitektur yang membagi kontrol dan pengambilan keputusan kepada beberapa node yang saling terhubung. Sistem ini tidak bergantung pada satu otoritas pusat untuk mengatur seluruh proses.

Blockchain merupakan salah satu teknologi yang dapat digunakan untuk menerapkan sistem terdesentralisasi. Blockchain menyimpan data dalam bentuk blok yang saling terhubung menggunakan hash. Setiap blok memiliki hubungan dengan blok sebelumnya sehingga perubahan data dapat diketahui melalui perbedaan nilai hash.

Web 3.0 merupakan visi perkembangan internet yang berfokus pada desentralisasi, transparansi, dan kontrol pengguna terhadap data. Konsep ini berbeda dengan Web 2.0 yang banyak menggunakan layanan terpusat dari perusahaan teknologi.

Dengan demikian, blockchain bukan satu-satunya teknologi yang dapat membangun sistem terdesentralisasi. Teknologi lain seperti jaringan peer-to-peer juga dapat digunakan untuk mendukung sistem tersebut.

### 1. Cara Kerja Blockchain

Blockchain merupakan rangkaian blok data yang saling terhubung. Setiap blok menyimpan informasi dan nilai hash yang digunakan untuk mengidentifikasi isi blok tersebut.

Hash adalah hasil pengolahan suatu data menggunakan algoritma tertentu. Pada praktikum ini digunakan algoritma SHA-256 yang menghasilkan nilai hash sepanjang 256 bit atau 64 karakter heksadesimal.

#### 1.1 Membuat Hash Menggunakan SHA-256

jalankan ini untuk membuat file Pythonya lewat Ubuntu:
```
nano hash_demo.py
```

lalu masukkkan kode program:

```python
import hashlib

teks = "Sistem Terdistribusi"

hasil_hash = hashlib.sha256(teks.encode()).hexdigest()

print("Teks       :", teks)
print("SHA-256    :", hasil_hash)
```

Jalankan program:

```
python3 hash_demo.py
```

Output:

```
Teks       : Sistem Terdistribusi
SHA-256    : e61751962942572dc9b5476cb915982acaf53af785d05734a52e3d9c91e6f407
```

**Pembahasan:**

Program tersebut menggunakan modul hashlib yang melakukan proses hashing.

1. import hashlib digunakan untuk memanggil modul hashlib agar program dapat menggunakan fungsi hashing.
2. teks = "Sistem Terdistribusi"` digunakan untuk menentukan data yang akan diproses.
3. teks.encode() mengubah teks menjadi bentuk byte yang diperlukan oleh fungsi SHA-256.
4. hashlib.sha256() melakukan proses hashing menggunakan algoritma SHA-256.
5. hexdigest() mengubah hasil hash menjadi representasi karakter heksadesimal.
6. print() menampilkan teks dan hasil hash ke terminal.
Hasil SHA-256 memiliki panjang tetap, yaitu 64 karakter heksadesimal. Apabila isi teks diubah, hasil hash yang diperoleh juga akan berubah.<br></br>


#### 1.2 Mengamati Perubahan Nilai Hash

Untuk memahami sifat hash, ubah isi variabel teks menjadi:
```python
teks = "Sistem Terdistribusi dan Terdesentralisasi"
```

Kemudian jalankan kembali:
```
python3 hash_demo.py
```

Output:
```
Teks       : Sistem Terdistribusi dan Terdesentralisasi
SHA-256    : f292bf262385e25b2d43172ae5b5f68c0c60fe1f27a72d36bad138c72ff85b8a
```

**Pembahasan:**

Perubahan teks menyebabkan nilai hash yang dihasilkan menjadi berbeda. Hal ini menunjukkan bahwa SHA-256 menghasilkan nilai yang bergantung pada isi data yang diproses. Salah satu sifat penting fungsi hash adalah perubahan kecil pada data dapat menghasilkan nilai hash yang sangat berbeda. Sifat ini berguna untuk mendeteksi perubahan data.<br></br>


**Tugas 1: Simpulan Proses Hash**

Berdasarkan percobaan, dapat disimpulkan bahwa proses hashing mengubah suatu data menjadi nilai hash dengan panjang tertentu. Algoritma SHA-256 menghasilkan nilai hash sepanjang 256 bit atau 64 karakter heksadesimal. Nilai hash dapat digunakan sebagai identitas digital dari suatu data. Apabila data mengalami perubahan, nilai hash yang dihasilkan juga akan berubah. Dalam blockchain, hash digunakan untuk menghubungkan blok dan membantu mendeteksi perubahan pada data.

### 2. Membuat Blockchain Sederhana

Pada bagian ini dibuat blockchain sederhana dengan nama UtdiBlockchain. Program terdiri dari tiga file utama, yaitu:

- **CoreBlockchain.py**
- **UtdiBlockchain.py**
- **blockhain_demo_01.py**

Ketiga file tersebut memiliki fungsi yang saling berkaitan dalam proses pembentukan dan penampilan blockchain.

#### 2.1 Menyiapkan Source Code

Ekstrak file source code ke dalam direktori kerja.

Jika file **src-11.tar.bz2** sudah diekstrak dan berada di direktori kerja, jalankan:
```
tar -xjf src-11.tar.bz2
```

Masuk ke direktori hasil ekstraksi:
```
cd src
ls
```

Output:
```
CoreBlockchain.py  UtdiBlockchain.py  blockhain_demo_01.py
```

**Pembahasan:**

Perintah **tar -xjf** digunakan untuk mengekstrak arsip dengan format bzip2. Setelah diekstrak, perintah **cd src** digunakan untuk masuk ke direktori source code. Perintah **ls** digunakan untuk menampilkan daftar file. Ketiga file tersebut merupakan komponen utama yang digunakan untuk membangun dan menjalankan demonstrasi blockchain.<br></br>


#### 2.2 Membuat CoreBlockchain.py

File **CoreBlockchain.py** berfungsi sebagai struktur dasar untuk membentuk sebuah blok.
Dalam menjalanakn CoreBlockchain.py tersebut gunakan perintah berikut:

```
nano CoreBlockchain.py
```

Kode program:
```python
import hashlib
import time

class CoreBlockchain:
    def __init__(self, idx, data, previous_hash):
        self.idx = idx
        self.timestamp = time.time()
        self.data = data
        self.previous_hash = previous_hash
        self.nonce = 0

        self.hash = self.count_hash()

    def count_hash(self):
        # combine all data in a block to be hashed.
        block_contents = (
            str(self.idx) +
            str(self.timestamp) +
            str(self.data) +
            str(self.previous_hash) +
            str(self.nonce)
        )

        return hashlib.sha256(block_contents.encode()).hexdigest()
```

**Pembahasan:**

File CoreBlockchain.py merupakan bagian utama yang digunakan untuk membentuk struktur dasar sebuah blok dalam blockchain. Program ini menggunakan library hashlib untuk menghasilkan hash dengan algoritma SHA-256 dan library time untuk mencatat waktu pembuatan blok. Setiap blok memiliki beberapa atribut, yaitu indeks, timestamp, data transaksi, hash dari blok sebelumnya, dan nonce. Fungsi count_hash() digunakan untuk menggabungkan seluruh informasi tersebut sebelum diproses menjadi nilai hash. Hasil hash menjadi identitas digital yang mewakili isi blok. Atribut previous_hash berfungsi menghubungkan satu blok dengan blok sebelumnya sehingga membentuk rangkaian blockchain. Dengan struktur ini, setiap blok memiliki informasi yang saling berkaitan dan perubahan data pada blok dapat menyebabkan nilai hash yang dihasilkan ikut berubah.<br></br>


#### 2.3 Membuat UtdiBlockchain.py

File **UtdiBlockchain.py** digunakan untuk mengelola rangkaian blok yang telah dibuat.

Kode program:
```python
import CoreBlockchain

class UtdiBlockchain:
    def __init__(self):
        self.chain = []
        self.init_genesis_block()

    def init_genesis_block(self):
        # Genesis is the first block in Blockchain
        first_block = CoreBlockchain.CoreBlockchain(
            0,
            "Blok Genesis / Awal",
            "0"
        )

        self.chain.append(first_block)

    def add_block(self, new_data):
        last_block = self.chain[-1]

        new_block = CoreBlockchain.CoreBlockchain(
            idx=len(self.chain),
            data=new_data,
            previous_hash=last_block.hash
        )

        self.chain.append(new_block)
```

**Pembahasan:**

File UtdiBlockchain.py berfungsi untuk mengelola rangkaian blok dalam blockchain dengan memanfaatkan class CoreBlockchain sebagai dasar pembentukan setiap blok. Program ini membuat sebuah list kosong bernama chain untuk menyimpan blok-blok yang terbentuk. Fungsi init_genesis_block() digunakan untuk membuat blok pertama atau genesis block dengan indeks 0, data "Blok Genesis / Awal", dan nilai previous_hash sebesar "0". Selanjutnya, blok tersebut dimasukkan ke dalam list menggunakan fungsi append().

Selain itu, terdapat fungsi add_block() yang digunakan untuk menambahkan blok baru ke dalam rangkaian blockchain. Fungsi ini mengambil blok terakhir untuk memperoleh nilai hash yang akan digunakan sebagai previous_hash pada blok berikutnya.<br></br>


#### 2.4 Membuat blockhain_demo_01.py

File **blockhain_demo_01.py** digunakan untuk menjalankan demonstrasi pembuatan blockchain dan menampilkan isi setiap blok.

Kode program:

```python
import UtdiBlockchain

informatika_blockchain = UtdiBlockchain.UtdiBlockchain()

# Membuat 2 data:
informatika_blockchain.add_block(
    "Bambang transfer ke Zaky sebesar 5 koin"
)

informatika_blockchain.add_block(
    "Zaky transfer ke Didik sebesar 10 koin"
)

# Cetak isi Blockchain
for block in informatika_blockchain.chain:
    print(f"Blok #{block.idx}")
    print(f"Data: {block.data}")
    print(f"Hash Sebelumnya: {block.previous_hash}")
    print(f"Hash Sekarang  : {block.hash}\n" + "-"*40)
```

**Pembahasan:**

File blockhain_demo_01.py digunakan untuk menguji proses kerja blockchain dengan memanfaatkan class UtdiBlockchain yang telah dibuat sebelumnya. Pada awal program, objek informatika_blockchain dibuat untuk membentuk rangkaian blockchain yang diawali dengan blok genesis. Selanjutnya, program menambahkan dua blok baru yang berisi contoh data transaksi antara Bambang, Zaky, dan Didik. Setelah proses penambahan selesai, perulangan for digunakan untuk mengambil setiap blok dari dalam chain. Program kemudian menampilkan nomor blok, isi transaksi, hash dari blok sebelumnya, dan hash blok saat ini. Hasilnya terdapat tiga blok yang saling terhubung, yaitu satu blok awal dan dua blok transaksi. Dari demonstrasi ini dapat diketahui bahwa setiap blok memiliki data dan nilai hash tersendiri, serta terhubung dengan blok sebelumnya melalui previous_hash.<br></br>


#### 2.5 Menjalankan Program Blockchain

Jalankan perintah:
```
python3 blockhain_demo_01.py
```

**output:**

```
Blok #0
Data: Blok Genesis / Awal
Hash Sebelumnya: 0
Hash Sekarang  : b8096faa81691f1885bbd26fc6b474e61a0b4410d4d72616c615f0857ae4d8bd
----------------------------------------
Blok #1
Data: Bambang transfer ke Zaky sebesar 5 koin
Hash Sebelumnya: b8096faa81691f1885bbd26fc6b474e61a0b4410d4d72616c615f0857ae4d8bd
Hash Sekarang  : 8e07558078e0ffce5211765ea3fb1135cdee4dd12d0567b4fdb631970498979f
----------------------------------------
Blok #2
Data: Zaky transfer ke Didik sebesar 10 koin
Hash Sebelumnya: 8e07558078e0ffce5211765ea3fb1135cdee4dd12d0567b4fdb631970498979f
Hash Sekarang  : 5662437f33677432afcd76080445bb68548037af61d4505c7e7ce728807d6175
```

**Pembahasan:**

Berdasarkan hasil program, blockchain berhasil membentuk tiga blok yang terdiri dari satu blok genesis dan dua blok transaksi. Blok pertama menjadi awal rangkaian blockchain, sedangkan blok kedua dan ketiga menyimpan data transaksi Bambang kepada Zaky serta Zaky kepada Didik. Setiap blok memiliki nilai hash yang berbeda sebagai identitas berdasarkan isi dan waktu pembuatannya. Terlihat bahwa nilai Hash Sebelumnya pada setiap blok baru sama dengan nilai Hash Sekarang dari blok sebelumnya. Hal ini menunjukkan bahwa setiap blok saling terhubung melalui mekanisme hashing SHA-256. Nilai hash dapat berubah ketika program dijalankan kembali karena setiap blok memiliki timestamp yang berbeda. Demonstrasi ini menunjukkan prinsip dasar pembentukan blockchain, meskipun belum menerapkan mekanisme validasi dan konsensus seperti pada blockchain sebenarnya.<br></br>


**Tugas 2: Penjelasan Source Code**

Berdasarkan ketiga source code, dapat disimpulkan bahwa setiap file memiliki tanggung jawab yang berbeda.

1. **CoreBlockchain.py** bertugas membentuk struktur blok, menyimpan informasi blok, dan menghitung hash menggunakan SHA-256.
2. **UtdiBlockchain.py** bertugas mengelola rangkaian blok, membuat blok genesis, serta menambahkan blok baru yang terhubung dengan hash blok sebelumnya.
3. **blockhain_demo_01.py** bertugas menjalankan demonstrasi pembuatan blockchain, memasukkan dua data transaksi, dan menampilkan informasi seluruh blok.<br></br>


### 3. Pengenalan Blockchain dan Ethereum

#### - Public Blockchain

Public blockchain merupakan jaringan blockchain yang dapat diakses oleh masyarakat umum. Pengguna dapat bergabung dan berinteraksi dengan jaringan tanpa harus menjadi anggota organisasi tertentu contohnya adalah Ethereum dan Bitcoin. Public blockchain memiliki sifat terbuka sehingga partisipasi jaringan tidak hanya dibatasi oleh satu organisasi. Data transaksi dapat diperiksa melalui jaringan sesuai aturan protokol yang digunakan.

#### - Private Blockchain

Private blockchain merupakan blockchain yang digunakan dalam lingkungan organisasi atau jaringan tertentu. Hak aksesnya dibatasi sehingga tidak semua orang dapat bergabung sebagai anggota jaringan. Private blockchain digunakan ketika suatu organisasi membutuhkan sistem pencatatan yang menggunakan teknologi blockchain, tetapi tetap ingin mengatur siapa saja yang dapat mengakses jaringan.

#### - Consortium Blockchain

Consortium blockchain merupakan blockchain yang digunakan oleh beberapa organisasi dengan akses terbatas pada anggota yang telah diizinkan. Berbeda dengan private blockchain yang biasanya dikelola oleh satu organisasi, consortium blockchain melibatkan beberapa organisasi dalam pengelolaan jaringan. Jenis blockchain ini dapat digunakan ketika beberapa organisasi membutuhkan sistem pencatatan bersama tanpa harus membuka akses kepada masyarakat umum.

#### - Ethereum

Ethereum merupakan platform blockchain publik yang mendukung penggunaan smart contracts dan aplikasi terdesentralisasi. Ethereum tidak hanya digunakan untuk mencatat transaksi aset digital, tetapi juga menyediakan lingkungan untuk menjalankan program yang disebut smart contracts. Ethereum memperluas penggunaan blockchain karena memungkinkan pengembang membuat aplikasi yang berjalan berdasarkan aturan program pada jaringan blockchain.<br></br>


### 4. Wallet MetaMask

Wallet merupakan perangkat lunak yang membantu pengguna mengelola akun blockchain. Wallet dapat digunakan untuk melihat alamat akun, memeriksa aset pada jaringan yang didukung, dan memberikan tanda tangan digital untuk interaksi tertentu.

Wallet tidak menyimpan seluruh blockchain di dalam perangkat pengguna. Wallet membantu mengelola informasi kredensial yang diperlukan untuk membuktikan kepemilikan akun dan memberikan persetujuan terhadap transaksi. Alamat akun dapat digunakan untuk mengenali tujuan pengiriman aset pada jaringan blockchain. Sementara itu, private key dan recovery phrase merupakan informasi rahasia yang harus dilindungi.<br></br>


### 5. Ethereum Testnet Sepolia

Testnet merupakan jaringan pengujian yang digunakan untuk mencoba fitur blockchain tanpa menggunakan aset digital bernilai nyata. Jaringan pengujian Ethereum yang digunakan adalah Sepolia. Testnet memiliki fungsi penting dalam pengembangan aplikasi blockchain. Pengembang dapat menguji interaksi aplikasi, transaksi, dan smart contract sebelum menerapkannya pada jaringan utama.

ETH yang digunakan pada testnet tidak memiliki nilai seperti ETH pada jaringan utama. Token pengujian hanya digunakan untuk kebutuhan pengembangan dan percobaan. Dengan menggunakan testnet, proses pembelajaran dapat dilakukan tanpa harus menggunakan aset digital sungguhan.<br></br>


### 6. Testnet Faucet

Faucet merupakan layanan yang digunakan untuk menyediakan token pengujian pada jaringan testnet sesuai ketentuan layanan tersebut.

Token testnet digunakan sebagai sarana pengujian agar pengguna dapat mencoba interaksi dengan jaringan blockchain tanpa menggunakan aset bernilai nyata. Penggunaan faucet merupakan bagian dari lingkungan pengembangan dan pengujian. Token yang diperoleh dari testnet tidak dapat dianggap sebagai aset sungguhan.
<br></br>


### 7. Web 3.0

Web 3.0 merupakan visi perkembangan internet yang berfokus pada desentralisasi, transparansi, dan kontrol pengguna terhadap data. Dalam ekosistem Web 3.0 terdapat beberapa istilah yang perlu dipahami, yaitu DApps, NFT, DEX, Tokenization, dan Stablecoins.

#### - DApps (Decentralized Applications)

DApps merupakan aplikasi terdesentralisasi yang berjalan dengan memanfaatkan jaringan blockchain atau infrastruktur terdesentralisasi lainnya. Berbeda dengan aplikasi biasa yang umumnya bergantung pada server pusat, DApps dapat menggunakan smart contract untuk menjalankan sebagian fungsi aplikasinya.

DApps memungkinkan pengguna berinteraksi dengan aplikasi melalui jaringan blockchain. Aturan dan proses tertentu dapat dijalankan oleh smart contract sehingga tidak seluruh mekanisme aplikasi harus bergantung pada satu server pusat. Contoh penggunaan DApps dapat ditemukan pada layanan keuangan terdesentralisasi, permainan berbasis blockchain, dan aplikasi pengelolaan aset digital.

#### - NFT (Non-Fungible Token)

NFT merupakan token digital yang memiliki identitas unik dan tidak dapat dipertukarkan secara langsung dengan token lain yang dianggap identik. NFT dapat digunakan untuk merepresentasikan kepemilikan atau identitas suatu objek digital.

NFT memiliki karakteristik berbeda dari token yang dapat dipertukarkan secara setara. Setiap NFT memiliki identitas atau informasi tertentu yang membedakannya dari NFT lainnya. Teknologi ini dapat digunakan untuk merepresentasikan karya digital, koleksi digital, dan berbagai bentuk aset digital lainnya.

#### - DEX (Decentralized Exchange)

DEX merupakan platform pertukaran aset digital yang menggunakan mekanisme terdesentralisasi. DEX dapat memanfaatkan smart contract untuk mengatur proses pertukaran berdasarkan aturan yang telah ditentukan.

DEX berbeda dari layanan pertukaran terpusat karena proses tertentu dapat dijalankan melalui smart contract pada jaringan blockchain. Konsep DEX menunjukkan bagaimana teknologi blockchain dapat digunakan untuk membangun layanan yang tidak sepenuhnya bergantung pada pengelola pusat.

#### - Tokenization

Tokenization merupakan proses merepresentasikan suatu aset atau hak tertentu dalam bentuk token digital pada jaringan blockchain. Melalui tokenization, informasi mengenai suatu aset dapat direpresentasikan menggunakan token digital. Token tersebut dapat memiliki informasi mengenai identitas, kepemilikan, atau hak tertentu sesuai aturan yang diterapkan.

#### - Stablecoins

Stablecoins merupakan jenis aset digital yang dirancang untuk mempertahankan nilai relatif stabil dengan mengacu pada aset atau mekanisme tertentu. Stablecoins memiliki tujuan untuk mengurangi perubahan nilai yang terlalu besar dibandingkan aset digital yang harganya dapat berubah secara signifikan.

Mekanisme kestabilannya dapat berbeda-beda, bergantung pada desain dan jenis stablecoin yang digunakan. Meskipun dirancang agar nilainya lebih stabil, stablecoins tetap memiliki risiko yang bergantung pada penerbit, mekanisme penjaminan, dan kondisi sistem yang digunakan.<br></br>


### 8. Peranti Pengembangan DApps pada Ethereum

Salah satu peranti pengembangan yang dapat digunakan untuk membangun dan menguji DApps pada Ethereum adalah Remix IDE. Remix IDE merupakan lingkungan pengembangan berbasis web yang mendukung penulisan, kompilasi, dan pengujian smart contract menggunakan bahasa Solidity. Beberapa alasan pemilihannya adalah:

1. **Berbasis web**

   Remix IDE dapat digunakan melalui browser sehingga pengguna tidak harus memasang seluruh perangkat pengembangan secara manual pada komputer.

2. **Mendukung Solidity**

   Solidity merupakan bahasa pemrograman yang umum digunakan untuk membuat smart contract pada Ethereum.

3. **Compiler terintegrasi**

   Remix menyediakan fasilitas kompilasi untuk memeriksa kode smart contract dan menghasilkan keluaran kompilasi.

4. **Fasilitas pengujian**

   Smart contract dapat diuji melalui lingkungan pengujian yang tersedia sehingga pengembang dapat memeriksa perilaku program sebelum digunakan pada jaringan tertentu.

5. **Integrasi dengan wallet**

   Remix mendukung integrasi dengan wallet untuk kebutuhan interaksi dengan jaringan blockchain yang didukung. Pengguna tetap harus memperhatikan keamanan akun dan jaringan yang dipilih.

6. **Mendukung proses pembelajaran**

   Fitur yang tersedia membantu pemula memahami alur pengembangan smart contract, mulai dari penulisan kode hingga pengujian.
<br></br>


## D. Kesimpulan

Sistem terdesentralisasi merupakan konsep yang memungkinkan kontrol dan pengambilan keputusan dilakukan oleh beberapa node tanpa bergantung pada satu otoritas pusat. Blockchain merupakan salah satu teknologi yang dapat digunakan untuk menerapkan sistem tersebut. Blockchain bekerja dengan menyimpan data dalam blok yang saling terhubung melalui nilai hash. Penggunaan SHA-256 membantu menghasilkan identitas digital dari data dan mendukung pendeteksian perubahan data.

Melalui pembuatan **UtdiBlockchain**, dapat dipahami bagaimana blok genesis dibuat, bagaimana data transaksi ditambahkan, dan bagaimana setiap blok menyimpan hash dari blok sebelumnya. Selain itu, pengenalan Ethereum memberikan pemahaman mengenai public blockchain, wallet, dan testnet. Materi Web 3.0 juga memperkenalkan konsep DApps, NFT, DEX, Tokenization, dan Stablecoins yang menunjukkan berbagai penerapan teknologi terdesentralisasi.
