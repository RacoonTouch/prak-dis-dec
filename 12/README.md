# Teknologi P2P (Peer-to-Peer)

## 0. Pengantar Teknologi P2P

Teknologi P2P terdiri atas sekumpulan nodes yang terhubung secara langsung tanpa adanya suatu server yang menjadi perantara. Jadi, node bisa berfungsi sebagai client sekaligus berfungsi sebagai server. Beberapa kemungkinan penggunaan teknologi ini adalah sebagai berikut:
- Berbagai file / file sharing
- Aplikasi Chat
- Aplikasi games

## 1. Koneksi antar nodes

```simple_chat.py
import socket
import threading
import sys

def terima_pesan(port_saya):
    server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    
    try:
        server_socket.bind(('0.0.0.0', port_saya))
        server_socket.listen(1)
        print(sys.stderr, f"\n[SERVER] Mendengarkan di port {port_saya}...")
        
        koneksi, alamat_peer = server_socket.accept()
        print(sys.stderr, f"\n[SERVER] Terhubung dengan peer: {alamat_peer}")
        
        while True:
            data = koneksi.recv(1024)
            if not data:
                print(sys.stderr, "\n[SERVER] Peer memutuskan koneksi.")
                break
            print(f"\n[Peer]: {data.decode('utf-8')}")
            
    except Exception as e:
        print(sys.stderr, f"[SERVER] Error: {e}")
    finally:
        server_socket.close()

def kirim_pesan(ip_tujuan, port_tujuan):
    client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    
    print(sys.stderr, f"[CLIENT] Mencoba terhubung ke {ip_tujuan}:{port_tujuan}...")
    try:
        client_socket.connect((ip_tujuan, port_tujuan))
        print(sys.stderr, "[CLIENT] Sukses terhubung!")
        
        print("Silakan ketik pesan dan tekan Enter (Ketik 'keluar' untuk berhenti):")
        while True:
            pesan = input()
            if pesan.lower() == 'keluar':
                break
            client_socket.sendall(pesan.encode('utf-8'))
            
    except Exception as e:
        print(sys.stderr, f"[CLIENT] Gagal terhubung atau mengirim pesan: {e}")
    finally:
        client_socket.close()

if __name__ == "__main__":
    print("=== Praktikum Modul 12 - Sub 01 ===")
    
    port_lokal = int(input("Masukkan PORT LOKAL untuk server Anda (contoh: 5001): "))
    
    thread_server = threading.Thread(target=terima_pesan, args=(port_lokal,))
    thread_server.daemon = True 
    thread_server.start()
    
    import time
    time.sleep(1)
    
    print("\n--- Konfigurasi Hubungan ke Peer Lain ---")
    ip_target = input("Masukkan IP TARGET (Peer tujuan, contoh: 192.168.1.10 atau localhost): ")
    port_target = int(input("Masukkan PORT TARGET (Port server peer tujuan): "))
    
    kirim_pesan(ip_target, port_target)
    
    print("\nProgram Selesai.")

```


Menjalankan Node 1 pada terminal VS code:

**Output :**

<img width="1150" height="333" alt="image" src="https://github.com/user-attachments/assets/f67fb0e2-b25b-4a91-ae00-0ac48615e9b6" />


Menjalanakan Node 2 pada terminal VS code:

**Output :**

<img width="989" height="319" alt="image" src="https://github.com/user-attachments/assets/8e1f793c-ca20-4697-8e39-1cf7757cb2e7" />


**Pembahasan Tugas:**

Program koneksi antar nodes menggunakan protokol TCP melalui modul socket dan threading agar dua komputer atau node dapat saling berkomunikasi secara langsung. Pada bagian pembukaan port, fungsi terima_pesan() membuat server socket, mengikatnya pada alamat IP 0.0.0.0 dan port lokal yang ditentukan, kemudian menjalankan listen() untuk menunggu koneksi dari node lain. Sementara itu, fungsi kirim_pesan() bertugas menghubungkan node ke alamat IP dan port tujuan menggunakan connect().

Pada proses penerimaan pesan, fungsi accept() digunakan untuk menerima koneksi dari node lain. Setelah terhubung, program menjalankan recv() untuk membaca pesan yang dikirimkan oleh peer, kemudian menampilkannya pada terminal. Proses penerimaan ini berjalan menggunakan thread terpisah sehingga program tetap dapat menjalankan fungsi pengiriman pesan. Pada proses pengiriman, pengguna memasukkan pesan melalui terminal, kemudian pesan diubah menjadi format byte menggunakan encode() dan dikirimkan melalui sendall(). Dengan demikian, kedua node dapat berperan sebagai pengirim sekaligus penerima pesan tanpa memerlukan server pusat sebagai perantara.<br></br>


## 2. DHT (Distributed Hash Table)
```dht.py
import hashlib

def hitung_hash_8bit(teks):
    sha1 = hashlib.sha1(teks.encode('utf-8')).hexdigest()
    return int(sha1[-2:], 16)

class NodeP2P:
    def __init__(self, nama_node):
        self.nama = nama_node
        self.id = hitung_hash_8bit(nama_node)
        self.penyimpanan_lokal = {} 
        print(f"Node '{self.nama}' berhasil dibuat dengan ID: {self.id}")

class LingkaranDHT:
    def __init__(self):
        self.daftar_node = []

    def tambah_node(self, node):
        self.daftar_node.append(node)
        self.daftar_node.sort(key=lambda x: x.id)

    def cari_node_terdekat(self, key_data):
        for node in self.daftar_node:
            if node.id >= key_data:
                return node
        return self.daftar_node[0]

    def simpan_data(self, nama_file, isi_konten):
        key_data = hitung_hash_8bit(nama_file)
        node_target = self.cari_node_terdekat(key_data)
        
        node_target.penyimpanan_lokal[key_data] = (nama_file, isi_konten)
        print(f"[SIMPAN] File '{nama_file}' (Key ID: {key_data}) disimpan di Node '{node_target.nama}' (Node ID: {node_target.id})")

    def cari_data(self, nama_file):
        key_data = hitung_hash_8bit(nama_file)
        node_target = self.cari_node_terdekat(key_data)
        
        print(f"\n[PENCARIAN] Mencari file '{nama_file}' dengan Key ID: {key_data}...")
        print(f"[ROUTING] Request diarahkan ke Node terdekat: '{node_target.nama}' (Node ID: {node_target.id})")
        
        if key_data in node_target.penyimpanan_lokal:
            nama, konten = node_target.penyimpanan_lokal[key_data]
            print(f"[SUKSES] Data ditemukan! Isi konten: '{konten}'")
        else:
            print("[GAGAL] Data tidak ditemukan di jaringan.")

if __name__ == "__main__":
    print("=== Praktikum Modul 12 - Teknologi P2P - Simulasi Distributed Hash Table (DHT) ===")
    
    dht = LingkaranDHT()
    
    node_a = NodeP2P("Node A")
    node_b = NodeP2P("Node B")
    node_c = NodeP2P("Node C")
    
    dht.tambah_node(node_a)
    dht.tambah_node(node_b)
    dht.tambah_node(node_c)
    
    print("\nUrutan Node dalam Lingkaran DHT (Ring):")
    for n in dht.daftar_node:
        print(f" -> Node ID: {n.id} ({n.nama})")
        
    dht.simpan_data("tugas_jaringan.pdf", "Konten: Laporan Praktikum Modul 1")
    dht.simpan_data("foto_makrab.jpg", "Konten: Data biner gambar makrab angkatan")
    dht.simpan_data("source_code.py", "Konten: print('Hello P2P')")
    
    dht.cari_data("tugas_jaringan.pdf")
    dht.cari_data("source_code.py")
    dht.cari_data("praktikum.py")

```
**Output :**

<img width="834" height="555" alt="image" src="https://github.com/user-attachments/assets/657506b2-e09d-4c09-ae2e-de6eedf8d228" />

**Pembahasan Tugas :**

Program DHT merupakan simulasi penyimpanan dan pencarian data dalam jaringan Peer-to-Peer yang terdiri dari tiga node, yaitu Node A, Node B, dan Node C. Setiap node memiliki identitas berupa ID yang diperoleh melalui fungsi hash SHA-1 dan dikonversi menjadi bilangan 8-bit. Nama file juga diproses menggunakan fungsi hash yang sama untuk menghasilkan Key ID. Selanjutnya, seluruh node diurutkan berdasarkan ID terkecil hingga terbesar untuk membentuk lingkaran DHT (DHT Ring). Ketika data disimpan, program menentukan node tujuan berdasarkan Key ID file sehingga setiap data ditempatkan pada node yang dianggap paling dekat berdasarkan aturan pencarian.

Mekanisme pencarian data dilakukan dengan menghitung Key ID dari nama file yang dicari, kemudian membandingkannya dengan ID setiap node yang telah diurutkan. Program memilih node pertama yang memiliki ID lebih besar atau sama dengan Key ID. Jika tidak ditemukan node yang memenuhi kondisi tersebut, pencarian kembali diarahkan ke node pertama dalam lingkaran. Setelah node tujuan ditentukan, program memeriksa penyimpanan lokal node tersebut. Jika data tersedia, isi konten akan ditampilkan sebagai hasil pencarian berhasil, sedangkan jika tidak tersedia, program menampilkan pesan bahwa data tidak ditemukan. Mekanisme ini menunjukkan bagaimana DHT membantu menentukan lokasi penyimpanan dan pencarian data berdasarkan identitas hash.

Algoritma pencarian DHT:
1. Pengguna memasukkan nama file yang ingin dicari.
2. Program menghitung Key ID menggunakan fungsi hash SHA-1.
3. Program memeriksa daftar node yang telah diurutkan berdasarkan ID.
4. Program memilih node pertama yang ID-nya lebih besar atau sama dengan Key ID.
5. Jika tidak ditemukan, program memilih node pertama dalam lingkaran DHT.
6. Program memeriksa apakah data tersedia pada penyimpanan lokal node tujuan.
7. Jika ditemukan, isi data ditampilkan. Jika tidak, program menampilkan pesan bahwa data tidak ditemukan.
<br></br>


## 3. Torrent
```read_torrent.py
import bcoding 
import hashlib

def baca_metadata_torrent(path_file_torrent):
    print(f"=== ANALISIS METADATA TORRENT: {path_file_torrent} ===")
    
    try:
        with open(path_file_torrent, 'rb') as f:
            data_torrent = bcoding.bdecode(f)
            
        print(f"[TRACKER URL] : {data_torrent.get('announce')}")
        
        info = data_torrent.get('info')
        if info:
            print(f"[NAMA FILE]   : {info.get('name')}")
            print(f"[UKURAN FILE] : {info.get('length')} bytes")
            print(f"[UKURAN PIECE]: {info.get('piece length')} bytes")
            
            info_bencoded = bcoding.bencode(info)
            info_hash = hashlib.sha1(info_bencoded).hexdigest()
            print(f"[INFO HASH]   : {info_hash}")
            
            jumlah_pieces = len(info.get('pieces')) // 20 
            print(f"[TOTAL PIECES]: {jumlah_pieces} potongan")
            
    except FileNotFoundError:
        print("Gagal: File .torrent tidak ditemukan. Pastikan path benar.")
    except Exception as e:
        print(f"Error saat membaca torrent: {e}")

if __name__ == "__main__":
    baca_metadata_torrent("FreeBSD-15.0-RELEASE-amd64-bootonly.iso.torrent")

```

1. Pengujian awal membaca metadata Torrent

**Output :**

<img width="1002" height="182" alt="image" src="https://github.com/user-attachments/assets/06869166-ffab-440c-aa01-4b1db28d2641" />


2. Pengujian parameter dengan file yang benar

**Output :**

<img width="1430" height="180" alt="image" src="https://github.com/user-attachments/assets/4db7bc86-ee48-418a-9fdd-9d7276eb45c5" />


3. Pengujian parameter dengan file yang tidak tersedia

**Output :**

<img width="1157" height="63" alt="image" src="https://github.com/user-attachments/assets/946a87e5-a35d-42f3-a97b-406ecc8c6872" />


**Pembahasan Tugas :**

Program Torrent digunakan untuk membaca dan menganalisis metadata dari sebuah file berekstensi .torrent menggunakan pustaka bcoding. File tersebut dibaca dalam mode biner, kemudian didekode untuk memperoleh informasi seperti alamat tracker, nama file, ukuran file, dan ukuran setiap potongan (piece). Program juga menghitung Info Hash menggunakan algoritma SHA-1 terhadap data bagian info yang telah dikodekan kembali. Sementara itu, jumlah potongan diperoleh dengan membagi panjang data pieces dengan 20 karena setiap hash potongan SHA-1 memiliki panjang 20 byte. Berdasarkan hasil pengujian, program berhasil menampilkan metadata FreeBSD dengan ukuran file 556255232 byte, ukuran piece 262144 byte, Info Hash f9abad3a1b4956e7545d27e010af8faa416d0ae5, dan total 2122 potongan.

Pada pengembangan program, dilakukan modifikasi agar nama file .torrent dapat dimasukkan sebagai parameter melalui terminal menggunakan pustaka argparse. Sebelumnya, nama file ditentukan secara langsung di dalam kode sehingga program hanya dapat membaca file yang telah ditetapkan. Setelah dimodifikasi, pengguna dapat menentukan file yang ingin dianalisis ketika menjalankan program tanpa perlu mengubah kode sumber. Pengujian menggunakan nama file yang benar menunjukkan bahwa metadata berhasil dibaca, sedangkan pengujian menggunakan tidak_ada.torrent menghasilkan pesan bahwa file tidak ditemukan. Hasil tersebut membuktikan bahwa program telah berhasil menerima parameter nama file serta menangani kondisi ketika file yang diminta tidak tersedia.



