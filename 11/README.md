# Sistem Terdesentralisasi, Blockchain dan Web 3.0

## Identitas Praktikum

## 1. Pendahuluan

Praktikum Modul 11 membahas pengenalan sistem terdesentralisasi, teknologi blockchain, dan Web 3.0. Praktikum ini bertujuan untuk memahami cara kerja blockchain menggunakan algoritma hash, membuat blockchain sederhana menggunakan Python, serta mengenal Ethereum dan penggunaan wallet MetaMask pada jaringan testnet Sepolia.

### Tujuan Praktikum

1. Memahami konsep sistem terdesentralisasi dan Web 3.0.
2. Memahami proses pembuatan hash menggunakan SHA-256.
3. Membuat blockchain sederhana menggunakan Python.
4. Memahami hubungan antarblok melalui previous hash.
5. Mengenal jenis-jenis blockchain dan Ethereum.
6. Mengenal MetaMask dan jaringan Ethereum Sepolia.
7. Memahami istilah DApps, NFT, DEX, Tokenization, dan Stablecoins.

## 2. Persiapan Praktikum

### 2.1 Perangkat yang Digunakan

- Sistem operasi Windows.
- WSL Ubuntu 24.04 LTS.
- Python 3.
- Visual Studio Code atau editor teks lainnya.
- Browser Firefox, Chrome, atau browser yang mendukung ekstensi MetaMask.
- Source code Modul 11 (`src-11.tar.bz2`).

### 2.2 Memeriksa Lingkungan WSL

membuka Ubuntu melalui Windows Terminal atau PowerShell.

Periksa versi Ubuntu:

```bash
lsb_release -a
```
output :
```
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 26.04.1 LTS
Release:        26.04
Codename:       resolute
```

Periksa Python:

```bash
python3 --version
```
*catatan : jika belum ada Python maka instal terlebih dahulu
```
sudo apt update
sudo apt install python3 -y
```

output ;
```
Python 3.14.4
```

Terminal menampilkan informasi distribusi Ubuntu dan versi Python yang terpasang. Blockchain sederhana ini tidak membutuhkan instalasi library Python tambahan karena menggunakan modul bawaan `hashlib` dan `time`.

## 3. Pembuatan Hash SHA-256

### 3.1 Tujuan

Memahami proses pembuatan hash dari suatu teks menggunakan algoritma SHA-256.
Hash merupakan hasil pengolahan suatu data menggunakan algoritma tertentu sehingga menghasilkan rangkaian karakter yang memiliki panjang tertentu.

### 3.2 Tahap 

Masuk ke direktori praktikum Modul 11.

Buat file:

```bash
nano hash_demo.py
```

Masukkan kode berikut:

```python
import hashlib

text = "UTDI"

hash_object = hashlib.sha256(text.encode('utf-8'))
hex_dig = hash_object.hexdigest()

print(f"SHA-256 Hash: {hex_dig}")

text = "Fakultas Teknologi Informasi"

hash_object = hashlib.sha256(text.encode('utf-8'))
hex_dig = hash_object.hexdigest()

print(f"SHA-256 Hash: {hex_dig}")
```

Simpan file, kemudian jalankan:

```bash
python3 hash_demo.py
```

### 3.3 Hasil yang Diharapkan

```text
SHA-256 Hash: e26d7d497c24e33ca2027102df133770c250847dd64280218fb7cb38a5127e64

SHA-256 Hash: 55763386b23c14645c89874760dd19a42023e7b67b080e4d0d142ac82ef608fa
```

### 3.4 Analisis Hasil

Berdasarkan percobaan, kedua teks menghasilkan hash yang berbeda meskipun diproses menggunakan algoritma yang sama.

SHA-256 menghasilkan hash sepanjang 256 bit atau 64 karakter hexadecimal.

Perubahan sedikit saja pada teks masukan akan menghasilkan nilai hash yang berbeda. Oleh karena itu, hash dapat digunakan untuk membantu memeriksa integritas data.

### 3.5 Kesimpulan Tugas 1

Algoritma SHA-256 dapat mengubah suatu teks menjadi nilai hash yang unik secara praktis. Proses ini merupakan salah satu dasar penting dalam teknologi blockchain karena setiap blok memiliki hash yang digunakan untuk menghubungkan blok satu dengan lainnya.

---

## 4. Pembuatan Blockchain Sederhana

### 4.1 Tujuan

Membuat blockchain sederhana menggunakan Python dengan nama `UtdiBlockchain`.

Blockchain terdiri atas kumpulan blok yang saling terhubung melalui nilai hash. Setiap blok menyimpan data, waktu pembuatan, nomor indeks, hash sebelumnya, dan hash miliknya sendiri.

### 4.2 Struktur Direktori

Siapkan struktur direktori berikut:

```text
11/
├── README.md
└── src/
    ├── CoreBlockchain.py
    ├── UtdiBlockchain.py
    ├── blockhain_demo_01.py
    └── hash_demo.py
```

Tiga file pertama berasal dari arsip source code yang diberikan pada Modul 11.

### 4.3 File CoreBlockchain.py

Buka file:

```bash
nano CoreBlockchain.py
```

Isi kode:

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
        # Menggabungkan seluruh data dalam blok
        block_contents = (
            str(self.idx) +
            str(self.timestamp) +
            str(self.data) +
            str(self.previous_hash) +
            str(self.nonce)
        )

        return hashlib.sha256(block_contents.encode()).hexdigest()
```

**Penjelasan kode:**

- `hashlib`: digunakan untuk menghasilkan hash SHA-256.
- `time`: digunakan untuk memperoleh waktu pembuatan blok.
- `idx`: menyimpan nomor indeks blok.
- `timestamp`: menyimpan waktu pembuatan blok.
- `data`: menyimpan informasi atau transaksi.
- `previous_hash`: menyimpan hash dari blok sebelumnya.
- `nonce`: angka yang digunakan dalam proses kriptografi.
- `count_hash()`: menggabungkan informasi blok dan menghasilkan hash.

### 4.4 File UtdiBlockchain.py

Buka file:

```bash
nano UtdiBlockchain.py
```

Isi kode:

```python
import CoreBlockchain

class UtdiBlockchain:
    def __init__(self):
        self.chain = []
        self.init_genesis_block()

    def init_genesis_block(self):
        # Genesis merupakan blok pertama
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

**Penjelasan kode:**

- `import CoreBlockchain`: menghubungkan file dengan kelas CoreBlockchain.
- `self.chain`: menyimpan kumpulan blok.
- `init_genesis_block()`: membuat blok pertama atau Genesis Block.
- `add_block()`: menambahkan blok baru ke dalam blockchain.
- `last_block`: mengambil blok terakhir.
- `previous_hash`: menghubungkan blok baru dengan hash blok sebelumnya.

### 4.5 File blockhain_demo_01.py

Buka file:

```bash
nano blockhain_demo_01.py
```

Isi kode:

```python
import UtdiBlockchain

informatika_blockchain = UtdiBlockchain.UtdiBlockchain()

# Membuat 2 data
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
    print(f"Hash Sekarang  : {block.hash}\n" + "-" * 40)
```

**Penjelasan kode:**

1. Mengimpor kelas UtdiBlockchain.
2. Membuat objek blockchain baru.
3. Menambahkan dua data transaksi.
4. Melakukan perulangan untuk membaca seluruh blok.
5. Menampilkan indeks, data, hash sebelumnya, dan hash sekarang.

### 4.6 Menjalankan Program

Pastikan terminal berada di direktori `src`.

Jalankan:

```bash
python3 blockhain_demo_01.py
```

### 4.7 Hasil yang Diharapkan

Program akan menampilkan tiga blok:

```text
Blok #0
Data: Blok Genesis / Awal
Hash Sebelumnya: 0
Hash Sekarang  : [Hash Genesis]
----------------------------------------

Blok #1
Data: Bambang transfer ke Zaky sebesar 5 koin
Hash Sebelumnya: [Hash Genesis]
Hash Sekarang  : [Hash Blok 1]
----------------------------------------

Blok #2
Data: Zaky transfer ke Didik sebesar 10 koin
Hash Sebelumnya: [Hash Blok 1]
Hash Sekarang  : [Hash Blok 2]
----------------------------------------
```

Catatan: Nilai hash aktual berbeda pada setiap eksekusi karena timestamp setiap blok berubah.

### 4.8 Analisis Hasil

Dari hasil program terlihat bahwa blockchain memiliki tiga blok, yaitu:

- Blok 0 merupakan Genesis Block atau blok pertama.
- Blok 1 berisi transaksi Bambang kepada Zaky.
- Blok 2 berisi transaksi Zaky kepada Didik.

Setiap blok menyimpan hash dari blok sebelumnya. Hubungan tersebut membuat blok-blok tersusun secara berantai.

### 4.9 Kesimpulan Tugas 2

Pembuatan blockchain sederhana menggunakan Python menunjukkan bahwa setiap blok dapat menyimpan informasi dan terhubung dengan blok sebelumnya melalui hash.

File `CoreBlockchain.py` bertugas membangun struktur dan hash blok, `UtdiBlockchain.py` mengatur kumpulan blok, sedangkan `blockhain_demo_01.py` digunakan untuk menjalankan dan menampilkan hasil blockchain.

---

## 5. Pengenalan Blockchain dan Ethereum

### 5.1 Tujuan

Memahami beberapa jenis blockchain serta mengenal Ethereum sebagai salah satu implementasi teknologi blockchain publik.

### 5.2 Jenis-Jenis Blockchain

Berdasarkan modul, terdapat tiga jenis blockchain:

**1. Public Blockchain**

Public blockchain merupakan jaringan blockchain yang dapat diikuti oleh siapa saja tanpa batasan keanggotaan tertentu.

**2. Private Blockchain**

Private blockchain merupakan blockchain yang digunakan dalam lingkungan privat. Hanya node tertentu dalam jaringan yang dapat menjadi anggota.

**3. Consortium Blockchain**

Consortium blockchain merupakan blockchain yang digunakan oleh lebih dari satu organisasi, tetapi keanggotaannya dibatasi hanya untuk organisasi atau anggota yang mendapatkan izin.

### 5.3 Pengenalan Ethereum

Ethereum merupakan salah satu platform blockchain publik yang dapat digunakan untuk menjalankan aplikasi terdesentralisasi.

Dalam praktikum ini Ethereum digunakan untuk mengenal penggunaan blockchain dan cryptocurrency melalui wallet MetaMask.

---

## 6. Instalasi dan Pengenalan MetaMask

### 6.1 Tujuan

Mengenal MetaMask sebagai wallet yang digunakan untuk berinteraksi dengan jaringan Ethereum.

### 6.2 Langkah Pengerjaan

1. Buka browser yang digunakan.
2. Kunjungi situs resmi MetaMask:

   https://metamask.io/

3. Pilih opsi instalasi ekstensi browser.
4. Pilih browser yang digunakan.
5. Ikuti petunjuk instalasi ekstensi.
6. Setelah terpasang, buka MetaMask.

### 6.3 Membuat Wallet

Ikuti tahapan berikut sesuai tampilan MetaMask:

1. Buka ekstensi MetaMask.
2. Pilih `Create a new wallet`.
3. Ikuti proses pembuatan wallet.
4. Buat password sesuai persyaratan aplikasi.
5. Simpan Recovery Phrase secara aman dan rahasia.
6. Selesaikan proses verifikasi Recovery Phrase.
7. Pastikan wallet berhasil dibuat.

**Penting:** Jangan membagikan Recovery Phrase, private key, password, atau informasi rahasia wallet kepada siapa pun. Jangan memasukkan informasi tersebut ke laporan atau screenshot.

Apabila proses pembuatan wallet memiliki batasan usia atau ketentuan yang tidak dapat dipenuhi, jangan mencoba melewatinya. Ikuti arahan dosen dan pendamping yang berwenang.

### 6.4 Hasil yang Diharapkan

MetaMask berhasil menampilkan halaman wallet dan informasi account.

### 6.5 Analisis

MetaMask berfungsi sebagai wallet untuk mengelola account dan berinteraksi dengan jaringan blockchain Ethereum.

Wallet juga dapat digunakan untuk mengirim dan menerima aset digital. Namun, praktikum ini menggunakan jaringan testnet sehingga tidak perlu menggunakan aset cryptocurrency sungguhan.

---

## 7. Menggunakan Ethereum Sepolia Testnet

### 7.1 Tujuan

Mengenal penggunaan jaringan testnet Ethereum untuk mencoba proses blockchain tanpa menggunakan ETH yang memiliki nilai nyata.

### 7.2 Mengenal Sepolia

Sepolia merupakan jaringan testnet Ethereum yang digunakan untuk pengujian dan pembelajaran.

ETH pada jaringan testnet tidak mempunyai nilai seperti ETH pada jaringan utama. Token tersebut digunakan untuk keperluan pengujian.

### 7.3 Mengaktifkan Sepolia

Ikuti tahapan berikut:

1. Buka MetaMask.
2. Masuk ke bagian Networks.
3. Aktifkan opsi `Show test networks`.
4. Cari dan pilih `Sepolia`.
5. Pastikan jaringan yang aktif adalah Ethereum Sepolia.

### 7.4 Hasil yang Diharapkan

MetaMask menampilkan jaringan Sepolia sebagai jaringan yang sedang digunakan.

### 7.5 Analisis

Penggunaan testnet memungkinkan pengguna mempelajari proses blockchain tanpa harus menggunakan cryptocurrency sungguhan.

Dengan demikian, pengujian dapat dilakukan pada lingkungan yang memang disediakan untuk pembelajaran dan percobaan.

---

## 8. Mendapatkan ETH Testnet dari Faucet

### 8.1 Tujuan

Mengenal proses mendapatkan token ETH testnet untuk keperluan pengujian pada jaringan Ethereum Sepolia.

### 8.2 Langkah Pengerjaan

1. Pastikan jaringan MetaMask telah menggunakan Sepolia.
2. Buka situs Chainlink Faucet:

   https://faucets.chain.link/

3. Pilih jaringan `Ethereum Sepolia`.
4. Ikuti petunjuk pada halaman faucet.
5. Hubungkan wallet sesuai permintaan.
6. Periksa kembali jaringan dan alamat wallet yang digunakan.
7. Ikuti proses konfirmasi yang diminta.
8. Tunggu sampai proses permintaan token selesai.

Gunakan hanya token testnet. Tidak perlu membeli ETH sungguhan atau menghubungkan wallet ke transaksi menggunakan uang nyata.

### 8.3 Hasil yang Diharapkan

Apabila permintaan berhasil, halaman faucet akan menampilkan status pengiriman token.

Pada contoh di halaman 22 modul, proses ditampilkan dengan status keberhasilan dan transaction hash.

### 8.4 Analisis

Faucet merupakan layanan yang menyediakan token testnet untuk keperluan pengujian.

Token yang diperoleh digunakan untuk mempelajari interaksi dengan jaringan blockchain, bukan sebagai aset yang memiliki nilai ekonomi nyata.

---

## 9. Tugas 3 – Pengenalan Istilah Blockchain dan Web 3.0

### 9.1 DApps

DApps atau Decentralized Applications merupakan aplikasi terdesentralisasi yang berjalan menggunakan jaringan blockchain atau infrastruktur terdesentralisasi.

DApps tidak bergantung sepenuhnya pada satu server pusat karena sebagian fungsi aplikasinya dapat dijalankan melalui smart contract.

### 9.2 NFT

NFT atau Non-Fungible Token merupakan token digital yang memiliki identitas unik dan tidak dapat dipertukarkan secara langsung dengan token lain yang identik nilainya.

NFT dapat digunakan untuk merepresentasikan kepemilikan atau identitas suatu aset digital.

### 9.3 DEX

DEX atau Decentralized Exchange merupakan platform pertukaran aset digital yang menggunakan sistem terdesentralisasi.

DEX memungkinkan proses pertukaran dilakukan melalui smart contract tanpa bergantung sepenuhnya pada perantara terpusat.

### 9.4 Tokenization

Tokenization merupakan proses mengubah representasi suatu aset atau hak menjadi token digital pada jaringan blockchain.

Token tersebut dapat merepresentasikan aset digital maupun aset dunia nyata sesuai rancangan sistemnya.

### 9.5 Stablecoins

Stablecoins merupakan jenis cryptocurrency yang dirancang untuk menjaga kestabilan nilai dengan mengacu pada aset tertentu, misalnya mata uang fiat.

Tujuannya adalah mengurangi perubahan nilai yang terlalu besar dibandingkan cryptocurrency yang memiliki volatilitas tinggi.

### 9.6 Peranti Pengembangan untuk Membangun DApps di Ethereum

Peranti pengembangan yang dapat digunakan untuk membangun DApps di Ethereum adalah **Remix IDE**.

Remix IDE merupakan lingkungan pengembangan yang dapat digunakan untuk menulis, menguji, dan melakukan kompilasi smart contract menggunakan bahasa Solidity.

**Alasan memilih Remix IDE:**

1. Mudah digunakan oleh pemula karena menyediakan editor kode berbasis web.
2. Mendukung bahasa pemrograman Solidity yang umum digunakan dalam pengembangan smart contract Ethereum.
3. Memiliki fasilitas compiler untuk mengompilasi smart contract.
4. Menyediakan lingkungan pengujian untuk menjalankan dan memeriksa smart contract.
5. Tidak mengharuskan pengguna memasang lingkungan pengembangan yang kompleks untuk percobaan dasar.
6. Dapat digunakan untuk mempelajari hubungan antara smart contract dan jaringan Ethereum.

Dengan berbagai fasilitas tersebut, Remix IDE merupakan pilihan yang sesuai untuk mempelajari dasar pengembangan aplikasi terdesentralisasi pada Ethereum.

---

## 10. Dokumentasi Praktikum

Dokumentasi berikut disiapkan untuk melengkapi bukti pelaksanaan praktikum.

| No. | Dokumentasi | Bukti yang Dilampirkan |
|---|---|---|
| 1 | Pengujian SHA-256 | Screenshot hasil hash |
| 2 | Pembuatan CoreBlockchain | Screenshot source code |
| 3 | Pembuatan UtdiBlockchain | Screenshot source code |
| 4 | Program Demo Blockchain | Screenshot source code |
| 5 | Eksekusi Blockchain | Screenshot hasil tiga blok |
| 6 | MetaMask | Screenshot halaman wallet tanpa informasi rahasia |
| 7 | Ethereum Sepolia | Screenshot jaringan testnet |
| 8 | Chainlink Faucet | Screenshot status permintaan token, jika berhasil |

Catatan: Screenshot harus berasal dari hasil pengerjaan sendiri. Jangan menampilkan Recovery Phrase, private key, password, atau informasi keamanan wallet.

---

## 11. Kesimpulan

Berdasarkan praktikum Modul 11, dapat disimpulkan bahwa sistem terdesentralisasi merupakan arsitektur yang memungkinkan pengelolaan dan pengambilan keputusan dilakukan oleh sejumlah node tanpa bergantung pada satu otoritas pusat.

Blockchain merupakan salah satu teknologi yang dapat digunakan untuk merealisasikan sistem terdesentralisasi. Setiap blok memiliki data dan hash yang saling terhubung sehingga membentuk suatu rantai blok.

Melalui implementasi menggunakan Python, proses pembuatan hash SHA-256, pembentukan Genesis Block, serta penambahan blok baru dapat dipahami secara langsung.

Selain itu, praktikum ini memperkenalkan Ethereum, MetaMask, dan jaringan Sepolia sebagai sarana untuk mempelajari penggunaan blockchain. Istilah DApps, NFT, DEX, Tokenization, dan Stablecoins juga memberikan pemahaman mengenai penerapan teknologi blockchain dalam Web 3.0.

Dengan demikian, praktikum ini memberikan pemahaman dasar mengenai cara kerja blockchain dan penerapannya dalam sistem terdesentralisasi.

---

## 12. Referensi

1. Modul 11 Praktikum Sistem Terdistribusi dan Terdesentralisasi, Universitas Teknologi Digital Indonesia.
2. Ethereum: https://ethereum.org/
3. MetaMask: https://metamask.io/
4. Chainlink Faucet: https://faucets.chain.link/
5. Remix IDE: https://remix.ethereum.org/
