# Arsitektur Microservices untuk Sistem Terdistribusi: GraphQL dan gRPC

## Bagian 1 — GraphQL Server
## Langkah 1 — Masuk ke folder GraphQL server dan memeriksa isi folder

Buka folder tempat meletakkan source code GraphQL melalui File Explorer.
Lalu ganti alamat folder atas tersebut menjadi powershell untuk membuka terminal
Ketik perintah berikut:
```
dir
```

Output seharusnya:
```
graphql-server.py
requirements.txt
.python-version
departemen-sdm.db
```

## Langkah 2 — Periksa versi Python

Di PowerShell yang tadi sudah terbuka, jalankan:
```
uv --version
```
Lalu jalankan:
```
uv python list
```
output:
```
  tip: a similar argument exists: '--version'

Usage: uv.exe --version <COMMAND>

For more information, try '--help'.
PS C:\Users\user\Downloads\college\all working smstr 3\ALL MODUL\PRAKTIKUM DISTRIBUSI dec\ming-9\src-09\src\graphql\server> uv --version
uv 0.13.1 (62faed335 2026-10-13 x86_64-pc-windows-msvc)
PS C:\Users\user\Downloads\college\all working smstr 3\ALL MODUL\PRAKTIKUM DISTRIBUSI dec\ming-9\src-09\src\graphql\server> uv python list
cpython-3.16.0a1-windows-x86_64-none                 <download available>
cpython-3.16.0a1+freethreaded-windows-x86_64-none    <download available>
cpython-3.15.0-windows-x86_64-none                   <download available>
cpython-3.15.0+freethreaded-windows-x86_64-none      <download available>
cpython-3.14.8-windows-x86_64-none                   C:\Users\user\AppData\Roaming\uv\python\cpython-3.14.8-windows-x86_64-none\python.exe
cpython-3.14.8-windows-x86_64-none                   C:\Users\user\.local\bin\python3.14.exe
cpython-3.14.8-windows-x86_64-none                   C:\Users\user\AppData\Roaming\uv\python\cpython-3.14-windows-x86_64-none\python.exe
cpython-3.14.8+freethreaded-windows-x86_64-none      <download available>
cpython-3.14.4-windows-x86_64-none                   C:\Users\user\AppData\Roaming\uv\python\cpython-3.14.4-windows-x86_64-none\python.exe
cpython-3.13.16-windows-x86_64-none                  <download available>
cpython-3.13.16+freethreaded-windows-x86_64-none     <download available>
cpython-3.12.15-windows-x86_64-none                  <download available>
cpython-3.11.17-windows-x86_64-none                  <download available>
cpython-3.10.22-windows-x86_64-none                  <download available>
cpython-3.9.25-windows-x86_64-none                   <download available>
cpython-3.8.20-windows-x86_64-none                   <download available>
pypy-3.12.14-windows-x86_64-none                     <download available>
pypy-3.11.16-windows-x86_64-none                     <download available>
pypy-3.10.16-windows-x86_64-none                     <download available>
pypy-3.9.19-windows-x86_64-none                      <download available>
pypy-3.8.16-windows-x86_64-none                      <download available>
graalpy-3.13.0-windows-x86_64-none                   <download available>
graalpy-3.12.0-windows-x86_64-none                   <download available>
graalpy-3.11.0-windows-x86_64-none                   <download available>
graalpy-3.10.0-windows-x86_64-none                   <download available>
```

## Langkah 3 — Menyesuaikan versi Python

Pastikan PowerShell masih berada di folder:
src\graphql\server dan jalankan perintah ini:
```
uv python pin 3.14
```
Perintah tersebut akan menyesuaikan file .python-version untuk menggunakan Python 3.14.

Setelah itu, jalankan:
```
uv python find
```
Muncul lokasi Python 3.14.8 di Windows seperti ini outputnya:
```
...\uv\python\cpython-3.14-windows-x86_64-none\python.exe
```

## Langkah 4 — Buat lingkungan virtual Python

Pastikan PowerShell masih berada di folder graphql\server lalu jalankan:
```
uv venv
```
Perintah ini membuat lingkungan Python khusus untuk proyek GraphQL Server, sehingga paket yang dipasang tidak bercampur dengan instalasi Python lainnya.

Setelah selesai, jalankan:
```
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```
Perintah kedua akan memasang seluruh library yang tercantum di requirements.txt dan alhasil yang output terminalnya:
```
.venv\Scripts\python.exe -r requirements.txt
Resolved 32 packages in 1.19s
Prepared 23 packages in 9.78s
Installed 32 packages in 1.02s
 + annotated-doc==0.0.4
 + annotated-types==0.7.0
 + anyio==4.13.0
 + click==8.4.0
 + colorama==0.4.6
 + cross-web==0.6.0
 + graphql-core==3.2.8
 + greenlet==3.5.0
 + h11==0.16.0
 + idna==3.15
 + libcst==1.8.6
 + markdown-it-py==4.2.0
 + mdurl==0.1.2
 + packaging==26.2
 + pydantic==2.13.4
 + pydantic-core==2.46.4
 + pygments==2.20.0
 + python-dateutil==2.9.0.post0
 + python-multipart==0.0.29
 + pyyaml==6.0.3
 + rich==15.0.0
 + shellingham==1.5.4
 + six==1.17.0
 + sqlalchemy==2.0.49
 + sqlmodel==0.0.38
 + starlette==1.0.0
 + strawberry-graphql==0.315.5
 + typer==0.25.1
 + typing-extensions==4.15.0
 + typing-inspection==0.4.2
 + uvicorn==0.47.0
 + websockets==16.0
```

## Langkah 5 — Menjalankan GraphQL Server

Sebelum menjalankan, ada satu hal penting: file graphql-server.py yang kita periksa sebelumnya hanya mendefinisikan schema GraphQL. Kita perlu menjalankannya melalui mekanisme server Strawberry yang sesuai.

jalankan:
```
uv run strawberry server --help
```

## Langkah 6 — Menyiapkan file server

1. Di folder graphql\server, ubah nama file:
   graphql-server.py menjadi graphql_server.py
2. Buka graphql_server.py menggunakan VS Code atau Notepad.
3. Tambahkan dua baris berikut di bagian paling bawah:
```
from strawberry.asgi import GraphQL

app = GraphQL(schema)
```
Jadi, bagian paling bawah file akan menjadi:
```
schema = strawberry.Schema(query=Query)

from strawberry.asgi import GraphQL

app = GraphQL(schema)
```
Simpan file dengan Ctrl + S. Tujuannya agar Uvicorn bisa menjalankan schema GraphQL sebagai server dan menyediakan endpoint /graphql, sesuai alamat yang digunakan oleh kode client.

## Langkah 7 — Menjalankan server

Jalankan:
```
uv run uvicorn graphql_server:app --reload
```
Jika berhasil, seharusnya muncul informasi server berjalan di alamat:
```
http://127.0.0.1:8000
```
Kemudian buka browser dan kunjungi alamat tersebut lalu di depannya tambahkan */graphql* akan menjadi seperti ini alhasil:
```
http://127.0.0.1:8000/graphql
```

<img width="644" height="429" alt="1" src="https://github.com/user-attachments/assets/9b064076-7692-4f3a-bed4-9b2e1fb7efbe" />

Seharusnya muncul halaman GraphQL dengan area untuk menulis query.

## Langkah 8 — Menguji pengambilan data SDM

Memasukkan query ini pada area GraphQL:
```
query {
  sdms {
    id
    npp
    nama
  }
}
```

<img width="580" height="372" alt="2" src="https://github.com/user-attachments/assets/e5ca2878-92ca-476b-a581-a8064f330051" />


Lalu Run yang ada tombol segitiga dipojok.

Output:
```
{
  "data": {
    "sdms": [
      {
        "id": 1,
        "npp": "112233",
        "nama": "Karyawan 1"
      },
      {
        "id": 2,
        "npp": "223344",
        "nama": "Karyawan 2"
      },
      {
        "id": 3,
        "npp": "334455",
        "nama": "Karyawan 3"
      }
    ]
  }
}
```

<img width="602" height="473" alt="2 outpuot" src="https://github.com/user-attachments/assets/81e4de56-5327-4fe3-ae25-3644ac88b124" />

Data tersebut berasal dari tabel sdm dalam database departemen-sdm.db.

## Langkah 9 — Membuka folder GraphQL Client

Kita di langkah ini tidak perlu tutup terminal GraphQL Server. Biarkan tetap berjalan.
1. Buka File Explorer.
2. Masuk ke folder:
```
09\src\graphql\client
```
Klik bagian alamat folder, ketik powershell, lalu tekan Enter.

## Langkah 10 — Menyesuaikan versi Python

Di PowerShell yang baru, jalankan:
```
uv python pin 3.14
```
output :
```
Updated `.python-version` from `cpython-3.14.5-linux-x86_64-gnu` -> `3.14`
```
Kemudian buat lingkungan virtual:
```
uv venv
```
output jika lingkungan venv bisa dan diaktifkan:
```
Using CPython 3.14.8
Creating virtual environment at: .venv
Activate with: .venv\Scripts\activate
```

## Langkah 11 — Menginstal dependensi GraphQL Client

Jalankan:
```
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```
Tunggu sampai instalasi selesai dan alhasil outputnya seperti ini:
```
Resolved 27 packages in 1.66s
Prepared 17 packages in 10.36s
Installed 27 packages in 2.12s
 + aiofiles==25.1.0
 + aiohappyeyeballs==2.6.1
 + aiohttp==3.13.5
 + aiosignal==1.4.0
 + anyio==4.13.0
 + attrs==26.1.0
 + backoff==2.2.1
 + botocore==1.43.9
 + certifi==2026.4.22
 + charset-normalizer==3.4.7
 + frozenlist==1.8.0
 + gql==4.0.0
 + graphql-core==3.2.8
 + h11==0.16.0
 + httpcore==1.0.9
 + httpx==0.28.1
 + idna==3.15
 + jmespath==1.1.0
 + multidict==6.7.1
 + propcache==0.5.2
 + python-dateutil==2.9.0.post0
 + requests==2.34.2
 + requests-toolbelt==1.0.0
 + six==1.17.0
 + urllib3==2.7.0
 + websockets==15.0.1
 + yarl==1.23.0
```

## Langkah 12 — Memeriksa kode GraphQL Client

Pastikan menggunakan powerShell baru tadi yang terdapat pada client dan jalankan:
```
notepad graphql-client.py
```
Pastikan alamat server di dalam kode adalah:
```
url = "http://localhost:8000/graphql"
```
Kalau sudah sesuai, simpan dan tutup Notepad.

## Langkah 13 — Menjalankan GraphQL Client

Di PowerShell, jalankan:
```
uv run python graphql-client.py
```
Output:
```
{'sdms': [{'id': 1, 'npp': '112233', 'nama': 'Karyawan 1'}, {'id': 2, 'npp': '223344', 'nama': 'Karyawan 2'}, {'id': 3, 'npp': '334455', 'nama': 'Karyawan 3'}]}
```
Data ini menunjukkan bahwa GraphQL Client berhasil mengirim query dan menerima respons dari GraphQL Server.

## Bagian 2 — gRPC Server
## Langkah 14 — Membuka folder gRPC Server

Biarkan terminal GraphQL Server tetap aktif kalo masih jalan. Kita buat PowerShell baru.
1. Buka File Explorer.
2. Masuk ke folder
```
09\src\grpc\server
```
Klik alamat folder, dan ketik powershell.

## Langkah 15 — Menyesuaikan Python

Jalankan:
```
uv python pin 3.14
```
output:
```
Updated `.python-version` from `/home/bpdp/.local/bin/python3.14` -> `3.14`
```
tujuannya adalah untuk menyesuaikan servernya pada python

Lalu buat lingkungan virtual:
```
uv venv
```
output:
```
Using CPython 3.14.8
Creating virtual environment at: .venv
Activate with: .venv\Scripts\activate
```

## Langkah 16 — Instal dependensi gRPC Server

Menjalankan:
```
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```
output:
```
Resolved 12 packages in 1.36s
Prepared 4 packages in 5.06s
Installed 12 packages in 908ms
 + annotated-types==0.7.0
 + greenlet==3.5.0
 + grpcio==1.80.0
 + grpcio-tools==1.80.0
 + protobuf==6.33.6
 + pydantic==2.13.4
 + pydantic-core==2.46.4
 + setuptools==82.0.1
 + sqlalchemy==2.0.49
 + sqlmodel==0.0.38
 + typing-extensions==4.15.0
 + typing-inspection==0.4.2
```
Tunggu sampai seluruh package selesai dipasang.

## Langkah 17 — Memperbaiki sedikit kode

Buka file:
```
notepad server.py
```
Cari bagian ini:
```
return user_pb2.SdmResponse()
```
Ubah menjadi:
```
return service_pb2.SdmResponse()
```
Simpan dengan Ctrl + S.

## Langkah 18 — Jalankan gRPC Server

Jalankan perintah:
```
uv run python server.py
```
Jika berhasil, server akan berjalan pada port 50051.

## Langkah 19 — Buka gRPC Client

1. Buka File Explorer.
2. Masuk ke folder:
```
09\src\grpc\client
```
Buka PowerShell baru dari folder tersebut.

## Langkah 20 — Sesuaikan Python dan instal dependensi

Jalankan:
```
uv python pin 3.14
```
output:
```
Updated `.python-version` from `/home/bpdp/.local/bin/python3.14` -> `3.14`
```
lalu jalankan selanjutnya:
```
uv venv
```
output :
```
Using CPython 3.14.8
Creating virtual environment at: .venv
Activate with: .venv\Scripts\activate
```
Terakhir jalankan:
```
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```
output:
```
Resolved 5 packages in 338ms
Installed 5 packages in 297ms
 + grpcio==1.80.0
 + grpcio-tools==1.80.0
 + protobuf==6.33.6
 + setuptools==82.0.1
 + typing-extensions==4.15.0
```
gRPC Server dan gRPC Client sudah aktif.

## Langkah 21 — Jalankan gRPC Client

Pastikan:
- Terminal gRPC Server masih berjalan.
- PowerShell kedua berada di folder 09\src\grpc\client.
- Instalasi dependensi client sudah berhasil.
Jalankan perintah:
```
uv run python client.py
```
output:
```
Sdm Name: Karyawan 1
Error: StatusCode.NOT_FOUND - User not found
```
Berdasarkan kode client di atas, program akan menguji dua ID:
1. ID 1 — Seharusnya berhasil menemukan data karyawan.
2. ID 10000 — Seharusnya menghasilkan respons NOT_FOUND karena data tidak tersedia.
Ini menunjukkan bahwa gRPC dapat menangani permintaan data yang tersedia maupun data yang tidak ditemukan.



















