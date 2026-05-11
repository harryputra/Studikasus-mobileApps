# MODUL PEMBELAJARAN MOBILE PROGRAMMING
## Integrasi Database Eksternal dengan REST API (FastAPI + Kotlin)
### Studi Kasus: Sistem Perpustakaan Sekolah

---

## BAGIAN 1 – PENDAHULUAN DAN TUJUAN

Modul ini dirancang untuk membimbing mahasiswa yang sedang menempuh mata kuliah Mobile Programming dalam membangun aplikasi Android yang mampu berkomunikasi dengan database eksternal. Topik yang diangkat adalah integrasi antara aplikasi Android berbasis Kotlin dengan REST API yang dibangun menggunakan framework FastAPI (Python) serta database MySQL/MariaDB.

Karena banyak mahasiswa belum memiliki pengalaman dengan bahasa Python, pendekatan yang digunakan adalah “*backend as a service template*”. Artinya, seluruh kode backend telah disediakan secara lengkap dan terstruktur. Mahasiswa akan belajar memahami bagaimana server bekerja, bagaimana endpoint dibuat, dan bagaimana data dikirimkan dalam format JSON tanpa perlu menulis kode Python dari awal. Mereka cukup menjalankan, mengamati, dan melakukan sedikit modifikasi terpandu. Fokus utama tetap pada pengembangan aplikasi Android menggunakan Kotlin dengan library Retrofit, Gson, dan Coroutines.

**Tujuan Pembelajaran:**

1. Mahasiswa mampu menjelaskan arsitektur komunikasi data tiga lapis: aplikasi mobile – REST API – database.
2. Mahasiswa mampu menjalankan server FastAPI yang sudah disediakan dan memahami fungsi setiap endpoint melalui dokumentasi Swagger.
3. Mahasiswa mampu melakukan uji coba endpoint API menggunakan Postman atau Insomnia.
4. Mahasiswa mampu mengonfigurasi Retrofit pada proyek Android dan mengonsumsi data dari REST API.
5. Mahasiswa mampu membangun antarmuka Android untuk menampilkan, menambah, mengubah, dan menghapus data dari server.
6. Mahasiswa mampu menerapkan logika bisnis sederhana seperti perhitungan denda keterlambatan pengembalian buku.

---

## BAGIAN 2 – STUDI KASUS: SISTEM PERPUSTAKAAN SEKOLAH

Kita akan membangun sebuah Sistem Informasi Perpustakaan Sekolah sederhana. Sistem ini digunakan oleh petugas perpustakaan (atau bisa juga oleh siswa dengan hak akses tertentu) melalui aplikasi Android. Adapun gambaran fungsionalnya adalah sebagai berikut.

**Deskripsi Umum:**
Perpustakaan sekolah memiliki koleksi buku yang dikelompokkan ke dalam kategori tertentu, ditulis oleh satu atau lebih penulis, dan diterbitkan oleh sebuah penerbit. Setiap buku memiliki data seperti judul, ISBN, tahun terbit, stok, dan informasi terkait. Siswa yang terdaftar dapat meminjam buku. Satu siswa dapat meminjam lebih dari satu buku sekaligus. Setiap transaksi peminjaman memiliki tanggal pinjam, tanggal jatuh tempo (due date), dan status. Ketika buku dikembalikan, sistem akan memeriksa apakah pengembalian melewati batas waktu. Jika terlambat, akan dikenakan denda yang dihitung berdasarkan jumlah hari keterlambatan dikali tarif denda per hari. Denda ini dicatat dan harus dilunasi. Buku yang dikembalikan akan menambah stok kembali.

**Fitur Utama:**

1. **Kelola Data Master**
   - Kategori: menambah, melihat, mengedit, menghapus kategori buku (misal: Fiksi, Non-Fiksi, Referensi).
   - Penulis: mengelola data penulis (nama, asal).
   - Penerbit: mengelola data penerbit (nama, kota).
2. **Kelola Buku**
   - Menambah buku baru beserta relasi ke kategori, penulis, penerbit.
   - Melihat daftar buku lengkap atau berdasarkan kategori/penulis.
   - Mengedit informasi buku.
   - Menghapus buku (jika tidak sedang dipinjam).
3. **Kelola Siswa**
   - Mendaftarkan siswa (NIS, nama, kelas, nomor telepon) agar dapat meminjam buku.
   - Melihat daftar siswa.
4. **Transaksi Peminjaman dan Pengembalian**
   - Mencatat peminjaman: memilih siswa dan buku yang dipinjam, menentukan tanggal pinjam dan otomatis menghitung tanggal jatuh tempo (misal 7 hari kemudian).
   - Mencatat pengembalian: memilih transaksi peminjaman yang masih aktif, lalu sistem secara otomatis menghitung denda jika terlambat.
   - Melihat seluruh riwayat peminjaman.

Fitur-fitur ini akan diakomodasi melalui REST API yang kita bangun menggunakan FastAPI. Selanjutnya aplikasi Android akan mengonsumsi API tersebut untuk menyediakan antarmuka bagi petugas perpustakaan.

---

## BAGIAN 3 – PERENCANAAN DATABASE

Untuk mendukung fungsionalitas di atas, kita perlu merancang basis data relasional. Berikut adalah deskripsi tabel-tabel yang akan digunakan beserta relasinya. Saya akan mendeskripsikannya secara naratif terlebih dahulu, lalu menuangkannya dalam kode SQLAlchemy pada bagian implementasi.

### 3.1. Tabel `kategori`
Tabel ini menyimpan kategori buku. Setiap kategori memiliki `id` sebagai primary key auto-increment, dan `nama` kategori yang unik.

### 3.2. Tabel `penulis`
Menyimpan data penulis. Kolom: `id` (PK, auto-increment), `nama`, dan `asal` (negara/kota asal penulis, boleh kosong).

### 3.3. Tabel `penerbit`
Menyimpan data penerbit. Kolom: `id` (PK), `nama`, dan `kota` (kota penerbit).

### 3.4. Tabel `buku`
Tabel ini menyimpan informasi buku. Kolom-kolomnya:
- `id` (PK)
- `judul` (string, wajib)
- `isbn` (string unik, wajib)
- `tahun_terbit` (integer)
- `stok` (integer, default 1)
- `id_kategori` (foreign key ke tabel `kategori`)
- `id_penerbit` (foreign key ke tabel `penerbit`)

Relasi many-to-many antara buku dan penulis ditangani melalui tabel perantara `buku_penulis`, karena satu buku bisa ditulis oleh beberapa penulis, dan satu penulis bisa menulis banyak buku.

### 3.5. Tabel `buku_penulis`
Tabel penghubung antara `buku` dan `penulis`. Hanya memiliki dua kolom: `id_buku` dan `id_penulis`, yang bersama-sama menjadi composite primary key, dan masing-masing foreign key ke buku dan penulis.

### 3.6. Tabel `siswa`
Menyimpan data siswa yang berhak meminjam. Kolom:
- `id` (PK)
- `nis` (string unik)
- `nama`
- `kelas` (misal: XA, XIB)
- `nomor_telepon` (string, opsional)

### 3.7. Tabel `peminjaman`
Merekam setiap transaksi peminjaman. Setiap baris mewakili satu buku yang dipinjam oleh seorang siswa pada satu waktu. Kolom:
- `id` (PK)
- `id_siswa` (FK ke `siswa`)
- `id_buku` (FK ke `buku`)
- `tanggal_pinjam` (date, wajib)
- `tanggal_jatuh_tempo` (date, wajib, dihitung otomatis)
- `tanggal_kembali` (date, nullable, diisi saat pengembalian)
- `denda` (integer, nullable, dihitung saat pengembalian jika telat)
- `status` (enum: ‘dipinjam’, ‘dikembalikan’; default ‘dipinjam’)

Logika stok: saat peminjaman, stok buku dikurangi 1. Saat pengembalian, stok dikembalikan bertambah 1. Validasi stok > 0 sebelum peminjaman.

### 3.8. Relasi Antar Tabel

Secara ringkas:
- `kategori` one-to-many `buku`
- `penerbit` one-to-many `buku`
- `buku` many-to-many `penulis` melalui `buku_penulis`
- `siswa` one-to-many `peminjaman`
- `buku` one-to-many `peminjaman`

Dengan skema ini, kita dapat melakukan query untuk mendapatkan daftar buku beserta kategori dan penulisnya, serta riwayat peminjaman seorang siswa.

---

## BAGIAN 4 – PERENCANAAN API

Setelah database dirancang, langkah berikutnya adalah menentukan endpoint REST API yang akan disediakan oleh server FastAPI. Endpoint ini akan mengikuti prinsip CRUD untuk setiap entitas, ditambah endpoint khusus untuk transaksi peminjaman dan pengembalian. Saya akan mendeskripsikan setiap kelompok endpoint beserta contoh JSON request dan response-nya. Perlu diingat bahwa basis URL adalah `http://<host>:8000/api/v1`.

### 4.1. Endpoint Kategori
- `GET /api/v1/kategori/` → Mendapatkan semua kategori. Response: list objek `{id, nama}`.
- `POST /api/v1/kategori/` → Membuat kategori baru. Request body: `{"nama":"Fiksi"}`. Response: objek yang dibuat.
- `GET /api/v1/kategori/{id}` → Mendapat detail satu kategori.
- `PUT /api/v1/kategori/{id}` → Mengubah nama kategori. Request body: `{"nama":"Non-Fiksi"}`
- `DELETE /api/v1/kategori/{id}` → Menghapus kategori (hanya jika tidak ada buku terkait).

### 4.2. Endpoint Penulis
- `GET /api/v1/penulis/` → Semua penulis.
- `POST /api/v1/penulis/` → Tambah penulis. Request: `{"nama":"Tere Liye", "asal":"Indonesia"}`.
- `GET /api/v1/penulis/{id}` → Detail penulis, termasuk daftar buku yang ditulis (bisa ditambahkan relasi).
- `PUT /api/v1/penulis/{id}` → Edit.
- `DELETE /api/v1/penulis/{id}` → Hapus.

### 4.3. Endpoint Penerbit
Serupa dengan penulis.

### 4.4. Endpoint Buku
- `GET /api/v1/buku/` → Daftar buku. Kita bisa menambahkan query parameter opsional untuk filter: `?kategori_id=1`, `?penulis_id=2`, `?search=judul`. Response menyertakan detail kategori, penerbit, dan list penulis.
- `POST /api/v1/buku/` → Tambah buku baru. Request body:
  ```json
  {
    "judul": "Laskar Pelangi",
    "isbn": "978-979-3062-79-2",
    "tahun_terbit": 2005,
    "stok": 5,
    "id_kategori": 1,
    "id_penerbit": 2,
    "id_penulis": [1]
  }
  ```
- `GET /api/v1/buku/{id}` → Detail buku.
- `PUT /api/v1/buku/{id}` → Update buku.
- `DELETE /api/v1/buku/{id}` → Hapus buku.

### 4.5. Endpoint Siswa
- CRUD standar: `/api/v1/siswa/` dengan field `nis`, `nama`, `kelas`, `nomor_telepon`.

### 4.6. Endpoint Peminjaman dan Pengembalian
- `POST /api/v1/peminjaman/` → Membuat peminjaman baru. Request body:
  ```json
  {
    "id_siswa": 1,
    "id_buku": 2,
    "tanggal_pinjam": "2026-05-11"
  }
  ```
  Server akan menghitung `tanggal_jatuh_tempo` dengan menambah 7 hari dari tanggal pinjam, mengurangi stok buku, dan menyimpan. Response: data peminjaman lengkap beserta status.
- `GET /api/v1/peminjaman/` → Daftar semua peminjaman, bisa difilter `?status=dipinjam` atau `?id_siswa=1`. Menyertakan data siswa dan buku.
- `PUT /api/v1/peminjaman/{id}/kembalikan` → Endpoint untuk pengembalian. Tidak perlu request body. Server akan mengisi `tanggal_kembali` dengan tanggal hari ini, menghitung selisih dengan `tanggal_jatuh_tempo`. Jika hari ini > jatuh tempo, hitung denda = selisih_hari * tarif (misal Rp 1000/hari). Kemudian status diubah menjadi ‘dikembalikan’, dan stok buku dikembalikan. Response: data peminjaman yang diperbarui.

---

## BAGIAN 5 – IMPLEMENTASI BACKEND FASTAPI

Sekarang kita masuk ke implementasi. Proyek backend akan dikemas dalam folder terstruktur. Saya akan menulis seluruh kode lengkap disertai penjelasan naratif untuk setiap file. Mahasiswa tinggal menyalin atau mengekstrak template ini dan menjalankannya. Penjelasan rinci membantu pengajar dalam menyampaikan materi.

### 5.1. Struktur Proyek Backend

```
perpustakaan_api/
│   .env
│   requirements.txt
│   main.py
│   database.py
│   models.py
│   schemas.py
│   crud.py
```

**Penjelasan singkat setiap file:**
- `.env`: berisi konfigurasi koneksi database (DSN).
- `requirements.txt`: daftar package Python yang diperlukan.
- `main.py`: file utama yang menjalankan FastAPI, mendefinisikan semua endpoint, dan melakukan routing.
- `database.py`: mengatur koneksi ke database menggunakan SQLAlchemy.
- `models.py`: mendefinisikan model tabel database sebagai kelas Python.
- `schemas.py`: mendefinisikan skema Pydantic untuk validasi request/response.
- `crud.py`: berisi fungsi-fungsi bantuan untuk operasi database (create, read, update, delete).

Dengan memisahkan seperti ini, kode menjadi lebih rapi dan mudah dipelajari.

### 5.2. Persiapan Environment

Sebelum memulai, mahasiswa harus memiliki Python 3.9+ dan pip. Instruksi yang diberikan dalam modul ini bersifat langkah demi langkah. Setelah Python terinstall, buka terminal atau command prompt, lalu buat folder proyek dan virtual environment:

```bash
mkdir perpustakaan_api
cd perpustakaan_api
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```

Kemudian buat file `requirements.txt` dengan isi:

```
fastapi==0.115.0
uvicorn[standard]==0.30.6
sqlalchemy==2.0.35
pymysql==1.1.1
python-dotenv==1.0.1
```

Lalu jalankan:

```bash
pip install -r requirements.txt
```

Selanjutnya, buat file `.env` di folder yang sama dengan isi (sesuaikan dengan kredensial MySQL/MariaDB lokal):

```
DATABASE_URL=mysql+pymysql://root:@localhost:3306/perpustakaan_sekolah
```

Pastikan database dengan nama `perpustakaan_sekolah` sudah dibuat di server MySQL (bisa lewat phpMyAdmin). Tidak perlu membuat tabel, karena SQLAlchemy akan membuatnya otomatis.

### 5.3. File `database.py`

File ini bertugas membuat engine SQLAlchemy, sesi lokal, dan base class untuk model. Kode lengkapnya adalah sebagai berikut:

```python
# database.py
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
import os
from dotenv import load_dotenv

# Memuat variabel dari file .env
load_dotenv()

DATABASE_URL = os.getenv("DATABASE_URL")

# Engine adalah gerbang utama ke database
engine = create_engine(DATABASE_URL)

# SessionLocal adalah kelas yang akan menghasilkan sesi database
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

# Base digunakan sebagai kelas dasar untuk semua model
Base = declarative_base()

def get_db():
    """
    Dependency FastAPI yang akan menyediakan sesi database untuk setiap request,
    lalu menutupnya setelah selesai.
    """
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

Penjelasan lebih lanjut: File ini membaca variabel lingkungan `DATABASE_URL` dari `.env`, membuat engine yang menghubungkan ke MySQL melalui PyMySQL, dan menyediakan fungsi `get_db()` yang akan digunakan di endpoint FastAPI.

### 5.4. File `models.py`

Di sinilah kita mendefinisikan tabel-tabel dalam bentuk kelas Python. Perhatikan bahwa setiap kelas mewarisi `Base` dari `database.py`. Relasi antar tabel didefinisikan menggunakan `relationship` dan `ForeignKey`.

```python
# models.py
from sqlalchemy import Column, Integer, String, Date, ForeignKey, Table, Enum
from sqlalchemy.orm import relationship
from database import Base
import enum

# Tabel asosiasi many-to-many antara buku dan penulis
buku_penulis = Table(
    'buku_penulis', Base.metadata,
    Column('id_buku', Integer, ForeignKey('buku.id', ondelete='CASCADE'), primary_key=True),
    Column('id_penulis', Integer, ForeignKey('penulis.id', ondelete='CASCADE'), primary_key=True)
)

class Kategori(Base):
    __tablename__ = 'kategori'
    id = Column(Integer, primary_key=True, index=True, autoincrement=True)
    nama = Column(String(100), unique=True, nullable=False)

    # Relasi ke buku
    buku = relationship('Buku', back_populates='kategori', lazy='selectin')

class Penulis(Base):
    __tablename__ = 'penulis'
    id = Column(Integer, primary_key=True, index=True, autoincrement=True)
    nama = Column(String(150), nullable=False)
    asal = Column(String(100), nullable=True)

    # Relasi many-to-many ke buku melalui tabel buku_penulis
    buku = relationship('Buku', secondary=buku_penulis, back_populates='penulis', lazy='selectin')

class Penerbit(Base):
    __tablename__ = 'penerbit'
    id = Column(Integer, primary_key=True, index=True, autoincrement=True)
    nama = Column(String(150), nullable=False)
    kota = Column(String(100), nullable=True)

    buku = relationship('Buku', back_populates='penerbit', lazy='selectin')

class Buku(Base):
    __tablename__ = 'buku'
    id = Column(Integer, primary_key=True, index=True, autoincrement=True)
    judul = Column(String(200), nullable=False)
    isbn = Column(String(20), unique=True, nullable=False)
    tahun_terbit = Column(Integer, nullable=True)
    stok = Column(Integer, default=1)

    id_kategori = Column(Integer, ForeignKey('kategori.id'))
    id_penerbit = Column(Integer, ForeignKey('penerbit.id'))

    kategori = relationship('Kategori', back_populates='buku')
    penerbit = relationship('Penerbit', back_populates='buku')
    penulis = relationship('Penulis', secondary=buku_penulis, back_populates='buku', lazy='selectin')

    peminjaman = relationship('Peminjaman', back_populates='buku', lazy='selectin')

class Siswa(Base):
    __tablename__ = 'siswa'
    id = Column(Integer, primary_key=True, index=True, autoincrement=True)
    nis = Column(String(20), unique=True, nullable=False)
    nama = Column(String(150), nullable=False)
    kelas = Column(String(20), nullable=False)
    nomor_telepon = Column(String(15), nullable=True)

    peminjaman = relationship('Peminjaman', back_populates='siswa', lazy='selectin')

class StatusPinjam(str, enum.Enum):
    dipinjam = 'dipinjam'
    dikembalikan = 'dikembalikan'

class Peminjaman(Base):
    __tablename__ = 'peminjaman'
    id = Column(Integer, primary_key=True, index=True, autoincrement=True)
    id_siswa = Column(Integer, ForeignKey('siswa.id'))
    id_buku = Column(Integer, ForeignKey('buku.id'))
    tanggal_pinjam = Column(Date, nullable=False)
    tanggal_jatuh_tempo = Column(Date, nullable=False)
    tanggal_kembali = Column(Date, nullable=True)
    denda = Column(Integer, nullable=True, default=0)
    status = Column(Enum(StatusPinjam), default=StatusPinjam.dipinjam)

    siswa = relationship('Siswa', back_populates='peminjaman')
    buku = relationship('Buku', back_populates='peminjaman')
```

Catatan penting: Kita menggunakan `lazy='selectin'` untuk memastikan data relasi ter-load saat query, sehingga response JSON bisa langsung menyertakan data terkait tanpa perlu query tambahan.

### 5.5. File `schemas.py`

Skema Pydantic digunakan untuk validasi data yang masuk dan keluar. Kita akan mendefinisikan skema dasar, skema create, skema update, dan skema yang menyertakan relasi.

```python
# schemas.py
from pydantic import BaseModel, Field
from typing import List, Optional
from datetime import date, datetime

# ---------- Kategori ----------
class KategoriBase(BaseModel):
    nama: str

class KategoriCreate(KategoriBase):
    pass

class KategoriOut(KategoriBase):
    id: int
    class Config:
        from_attributes = True

# ---------- Penulis ----------
class PenulisBase(BaseModel):
    nama: str
    asal: Optional[str] = None

class PenulisCreate(PenulisBase):
    pass

class PenulisOut(PenulisBase):
    id: int
    class Config:
        from_attributes = True

# ---------- Penerbit ----------
class PenerbitBase(BaseModel):
    nama: str
    kota: Optional[str] = None

class PenerbitCreate(PenerbitBase):
    pass

class PenerbitOut(PenerbitBase):
    id: int
    class Config:
        from_attributes = True

# ---------- Buku ----------
class BukuBase(BaseModel):
    judul: str
    isbn: str
    tahun_terbit: Optional[int] = None
    stok: int = 1
    id_kategori: int
    id_penerbit: int
    id_penulis: List[int] = []

class BukuCreate(BukuBase):
    pass

class BukuOut(BaseModel):
    id: int
    judul: str
    isbn: str
    tahun_terbit: Optional[int]
    stok: int
    kategori: Optional[KategoriOut]
    penerbit: Optional[PenerbitOut]
    penulis: List[PenulisOut] = []
    class Config:
        from_attributes = True

# ---------- Siswa ----------
class SiswaBase(BaseModel):
    nis: str
    nama: str
    kelas: str
    nomor_telepon: Optional[str] = None

class SiswaCreate(SiswaBase):
    pass

class SiswaOut(SiswaBase):
    id: int
    class Config:
        from_attributes = True

# ---------- Peminjaman ----------
class PeminjamanCreate(BaseModel):
    id_siswa: int
    id_buku: int
    tanggal_pinjam: date

class PeminjamanOut(BaseModel):
    id: int
    id_siswa: int
    id_buku: int
    tanggal_pinjam: date
    tanggal_jatuh_tempo: date
    tanggal_kembali: Optional[date]
    denda: Optional[int]
    status: str
    siswa: Optional[SiswaOut]
    buku: Optional[BukuOut]

    class Config:
        from_attributes = True
```

### 5.6. File `crud.py`

Fungsi-fungsi CRUD akan kita tempatkan di file terpisah untuk menjaga kebersihan kode `main.py`. Di sini kita tulis operasi database untuk setiap model.

```python
# crud.py
from sqlalchemy.orm import Session
from sqlalchemy import and_
import models, schemas
from datetime import date, timedelta
from typing import List, Optional

# ---------- Kategori ----------
def get_kategori(db: Session, kategori_id: int):
    return db.query(models.Kategori).filter(models.Kategori.id == kategori_id).first()

def get_all_kategori(db: Session, skip: int = 0, limit: int = 100):
    return db.query(models.Kategori).offset(skip).limit(limit).all()

def create_kategori(db: Session, kategori: schemas.KategoriCreate):
    db_kategori = models.Kategori(nama=kategori.nama)
    db.add(db_kategori)
    db.commit()
    db.refresh(db_kategori)
    return db_kategori

def update_kategori(db: Session, kategori_id: int, nama: str):
    kat = get_kategori(db, kategori_id)
    if kat:
        kat.nama = nama
        db.commit()
        db.refresh(kat)
    return kat

def delete_kategori(db: Session, kategori_id: int):
    kat = get_kategori(db, kategori_id)
    if kat:
        # Cek apakah ada buku terkait
        if db.query(models.Buku).filter(models.Buku.id_kategori == kategori_id).count() > 0:
            return False
        db.delete(kat)
        db.commit()
        return True
    return False

# ---------- Penulis ----------
def get_penulis(db: Session, penulis_id: int):
    return db.query(models.Penulis).filter(models.Penulis.id == penulis_id).first()

def get_all_penulis(db: Session, skip: int = 0, limit: int = 100):
    return db.query(models.Penulis).offset(skip).limit(limit).all()

def create_penulis(db: Session, penulis: schemas.PenulisCreate):
    db_penulis = models.Penulis(**penulis.dict())
    db.add(db_penulis)
    db.commit()
    db.refresh(db_penulis)
    return db_penulis

def update_penulis(db: Session, penulis_id: int, penulis: schemas.PenulisCreate):
    p = get_penulis(db, penulis_id)
    if p:
        p.nama = penulis.nama
        p.asal = penulis.asal
        db.commit()
        db.refresh(p)
    return p

def delete_penulis(db: Session, penulis_id: int):
    p = get_penulis(db, penulis_id)
    if p:
        db.delete(p)
        db.commit()
        return True
    return False

# ---------- Penerbit ----------
def get_penerbit(db: Session, penerbit_id: int):
    return db.query(models.Penerbit).filter(models.Penerbit.id == penerbit_id).first()

def get_all_penerbit(db: Session, skip: int = 0, limit: int = 100):
    return db.query(models.Penerbit).offset(skip).limit(limit).all()

def create_penerbit(db: Session, penerbit: schemas.PenerbitCreate):
    db_penerbit = models.Penerbit(**penerbit.dict())
    db.add(db_penerbit)
    db.commit()
    db.refresh(db_penerbit)
    return db_penerbit

def update_penerbit(db: Session, penerbit_id: int, penerbit: schemas.PenerbitCreate):
    p = get_penerbit(db, penerbit_id)
    if p:
        p.nama = penerbit.nama
        p.kota = penerbit.kota
        db.commit()
        db.refresh(p)
    return p

def delete_penerbit(db: Session, penerbit_id: int):
    p = get_penerbit(db, penerbit_id)
    if p:
        db.delete(p)
        db.commit()
        return True
    return False

# ---------- Buku ----------
def get_buku(db: Session, buku_id: int):
    return db.query(models.Buku).filter(models.Buku.id == buku_id).first()

def get_all_buku(db: Session, skip: int = 0, limit: int = 100,
                 kategori_id: Optional[int] = None, penulis_id: Optional[int] = None,
                 search: Optional[str] = None):
    query = db.query(models.Buku)
    if kategori_id:
        query = query.filter(models.Buku.id_kategori == kategori_id)
    if penulis_id:
        query = query.filter(models.Buku.penulis.any(models.Penulis.id == penulis_id))
    if search:
        query = query.filter(models.Buku.judul.ilike(f"%{search}%"))
    return query.offset(skip).limit(limit).all()

def create_buku(db: Session, buku: schemas.BukuCreate):
    db_buku = models.Buku(
        judul=buku.judul,
        isbn=buku.isbn,
        tahun_terbit=buku.tahun_terbit,
        stok=buku.stok,
        id_kategori=buku.id_kategori,
        id_penerbit=buku.id_penerbit
    )
    # Mengaitkan penulis
    if buku.id_penulis:
        penulis_list = db.query(models.Penulis).filter(models.Penulis.id.in_(buku.id_penulis)).all()
        db_buku.penulis = penulis_list
    db.add(db_buku)
    db.commit()
    db.refresh(db_buku)
    return db_buku

def update_buku(db: Session, buku_id: int, buku: schemas.BukuCreate):
    db_buku = get_buku(db, buku_id)
    if not db_buku:
        return None
    db_buku.judul = buku.judul
    db_buku.isbn = buku.isbn
    db_buku.tahun_terbit = buku.tahun_terbit
    db_buku.stok = buku.stok
    db_buku.id_kategori = buku.id_kategori
    db_buku.id_penerbit = buku.id_penerbit
    # Update penulis
    penulis_list = db.query(models.Penulis).filter(models.Penulis.id.in_(buku.id_penulis)).all()
    db_buku.penulis = penulis_list
    db.commit()
    db.refresh(db_buku)
    return db_buku

def delete_buku(db: Session, buku_id: int):
    db_buku = get_buku(db, buku_id)
    if db_buku:
        # Cek apakah buku masih dipinjam (status dipinjam)
        aktif = db.query(models.Peminjaman).filter(
            models.Peminjaman.id_buku == buku_id,
            models.Peminjaman.status == models.StatusPinjam.dipinjam
        ).count()
        if aktif > 0:
            return False
        db.delete(db_buku)
        db.commit()
        return True
    return False

# ---------- Siswa ----------
def get_siswa(db: Session, siswa_id: int):
    return db.query(models.Siswa).filter(models.Siswa.id == siswa_id).first()

def get_all_siswa(db: Session, skip: int = 0, limit: int = 100):
    return db.query(models.Siswa).offset(skip).limit(limit).all()

def create_siswa(db: Session, siswa: schemas.SiswaCreate):
    db_siswa = models.Siswa(**siswa.dict())
    db.add(db_siswa)
    db.commit()
    db.refresh(db_siswa)
    return db_siswa

def update_siswa(db: Session, siswa_id: int, siswa: schemas.SiswaCreate):
    s = get_siswa(db, siswa_id)
    if s:
        s.nis = siswa.nis
        s.nama = siswa.nama
        s.kelas = siswa.kelas
        s.nomor_telepon = siswa.nomor_telepon
        db.commit()
        db.refresh(s)
    return s

def delete_siswa(db: Session, siswa_id: int):
    s = get_siswa(db, siswa_id)
    if s:
        db.delete(s)
        db.commit()
        return True
    return False

# ---------- Peminjaman ----------
TARIF_DENDA_PER_HARI = 1000  # Rupiah

def create_peminjaman(db: Session, peminjaman: schemas.PeminjamanCreate):
    # Cek stok buku
    buku = db.query(models.Buku).filter(models.Buku.id == peminjaman.id_buku).first()
    if not buku or buku.stok < 1:
        return None
    # Hitung tanggal jatuh tempo 7 hari setelah pinjam
    tgl_jatuh_tempo = peminjaman.tanggal_pinjam + timedelta(days=7)
    db_peminjaman = models.Peminjaman(
        id_siswa=peminjaman.id_siswa,
        id_buku=peminjaman.id_buku,
        tanggal_pinjam=peminjaman.tanggal_pinjam,
        tanggal_jatuh_tempo=tgl_jatuh_tempo,
        status=models.StatusPinjam.dipinjam
    )
    # Kurangi stok
    buku.stok -= 1
    db.add(db_peminjaman)
    db.commit()
    db.refresh(db_peminjaman)
    return db_peminjaman

def get_peminjaman(db: Session, peminjaman_id: int):
    return db.query(models.Peminjaman).filter(models.Peminjaman.id == peminjaman_id).first()

def get_all_peminjaman(db: Session, skip: int = 0, limit: int = 100,
                       status: Optional[str] = None, id_siswa: Optional[int] = None):
    query = db.query(models.Peminjaman)
    if status:
        query = query.filter(models.Peminjaman.status == status)
    if id_siswa:
        query = query.filter(models.Peminjaman.id_siswa == id_siswa)
    return query.offset(skip).limit(limit).all()

def kembalikan_buku(db: Session, peminjaman_id: int):
    peminjaman = get_peminjaman(db, peminjaman_id)
    if not peminjaman or peminjaman.status != models.StatusPinjam.dipinjam:
        return None
    # Set tanggal kembali hari ini
    today = date.today()
    peminjaman.tanggal_kembali = today
    # Hitung denda jika terlambat
    if today > peminjaman.tanggal_jatuh_tempo:
        selisih = (today - peminjaman.tanggal_jatuh_tempo).days
        peminjaman.denda = selisih * TARIF_DENDA_PER_HARI
    else:
        peminjaman.denda = 0
    peminjaman.status = models.StatusPinjam.dikembalikan
    # Tambah stok buku
    buku = db.query(models.Buku).filter(models.Buku.id == peminjaman.id_buku).first()
    if buku:
        buku.stok += 1
    db.commit()
    db.refresh(peminjaman)
    return peminjaman
```

Perhatikan bahwa fungsi `create_peminjaman` akan otomatis mengurangi stok dan menghitung tanggal jatuh tempo. Fungsi `kembalikan_buku` melakukan kalkulasi denda dengan tarif Rp 1.000 per hari keterlambatan.

### 5.7. File `main.py`

Ini adalah file utama tempat FastAPI dijalankan dan semua endpoint didefinisikan. Kita akan menyusun endpoint dengan rapi, memanfaatkan `APIRouter` agar kode tidak terlalu panjang dalam satu file, namun untuk kemudahan pemula, kita bisa menuliskan semua endpoint langsung di `main.py` dengan bantuan dependencies `get_db`. Berikut implementasinya:

```python
# main.py
from fastapi import FastAPI, Depends, HTTPException, Query
from sqlalchemy.orm import Session
from typing import List, Optional
import models, schemas, crud
from database import engine, get_db

# Membuat semua tabel jika belum ada (harus dijalankan sekali)
models.Base.metadata.create_all(bind=engine)

app = FastAPI(title="API Perpustakaan Sekolah", version="1.0.0")

# ---------- KATEGORI ----------
@app.get("/api/v1/kategori/", response_model=List[schemas.KategoriOut])
def baca_kategori(skip: int = 0, limit: int = 100, db: Session = Depends(get_db)):
    kategori = crud.get_all_kategori(db, skip=skip, limit=limit)
    return kategori

@app.post("/api/v1/kategori/", response_model=schemas.KategoriOut, status_code=201)
def tambah_kategori(kat: schemas.KategoriCreate, db: Session = Depends(get_db)):
    return crud.create_kategori(db, kat)

@app.get("/api/v1/kategori/{kategori_id}", response_model=schemas.KategoriOut)
def detail_kategori(kategori_id: int, db: Session = Depends(get_db)):
    kat = crud.get_kategori(db, kategori_id)
    if not kat:
        raise HTTPException(status_code=404, detail="Kategori tidak ditemukan")
    return kat

@app.put("/api/v1/kategori/{kategori_id}", response_model=schemas.KategoriOut)
def ubah_kategori(kategori_id: int, nama_baru: schemas.KategoriCreate, db: Session = Depends(get_db)):
    kat = crud.update_kategori(db, kategori_id, nama_baru.nama)
    if not kat:
        raise HTTPException(status_code=404, detail="Kategori tidak ditemukan")
    return kat

@app.delete("/api/v1/kategori/{kategori_id}")
def hapus_kategori(kategori_id: int, db: Session = Depends(get_db)):
    berhasil = crud.delete_kategori(db, kategori_id)
    if not berhasil:
        raise HTTPException(status_code=400, detail="Kategori tidak dapat dihapus (mungkin masih ada buku terkait)")
    return {"message": "Kategori berhasil dihapus"}

# ---------- PENULIS ----------
@app.get("/api/v1/penulis/", response_model=List[schemas.PenulisOut])
def baca_penulis(skip: int = 0, limit: int = 100, db: Session = Depends(get_db)):
    return crud.get_all_penulis(db, skip, limit)

@app.post("/api/v1/penulis/", response_model=schemas.PenulisOut, status_code=201)
def tambah_penulis(penulis: schemas.PenulisCreate, db: Session = Depends(get_db)):
    return crud.create_penulis(db, penulis)

@app.get("/api/v1/penulis/{penulis_id}", response_model=schemas.PenulisOut)
def detail_penulis(penulis_id: int, db: Session = Depends(get_db)):
    p = crud.get_penulis(db, penulis_id)
    if not p:
        raise HTTPException(status_code=404, detail="Penulis tidak ditemukan")
    return p

@app.put("/api/v1/penulis/{penulis_id}", response_model=schemas.PenulisOut)
def ubah_penulis(penulis_id: int, penulis: schemas.PenulisCreate, db: Session = Depends(get_db)):
    p = crud.update_penulis(db, penulis_id, penulis)
    if not p:
        raise HTTPException(status_code=404, detail="Penulis tidak ditemukan")
    return p

@app.delete("/api/v1/penulis/{penulis_id}")
def hapus_penulis(penulis_id: int, db: Session = Depends(get_db)):
    if not crud.delete_penulis(db, penulis_id):
        raise HTTPException(status_code=404, detail="Penulis tidak ditemukan")
    return {"message": "Penulis berhasil dihapus"}

# ---------- PENERBIT ----------
@app.get("/api/v1/penerbit/", response_model=List[schemas.PenerbitOut])
def baca_penerbit(skip: int = 0, limit: int = 100, db: Session = Depends(get_db)):
    return crud.get_all_penerbit(db, skip, limit)

@app.post("/api/v1/penerbit/", response_model=schemas.PenerbitOut, status_code=201)
def tambah_penerbit(penerbit: schemas.PenerbitCreate, db: Session = Depends(get_db)):
    return crud.create_penerbit(db, penerbit)

@app.get("/api/v1/penerbit/{penerbit_id}", response_model=schemas.PenerbitOut)
def detail_penerbit(penerbit_id: int, db: Session = Depends(get_db)):
    p = crud.get_penerbit(db, penerbit_id)
    if not p:
        raise HTTPException(status_code=404, detail="Penerbit tidak ditemukan")
    return p

@app.put("/api/v1/penerbit/{penerbit_id}", response_model=schemas.PenerbitOut)
def ubah_penerbit(penerbit_id: int, penerbit: schemas.PenerbitCreate, db: Session = Depends(get_db)):
    p = crud.update_penerbit(db, penerbit_id, penerbit)
    if not p:
        raise HTTPException(status_code=404, detail="Penerbit tidak ditemukan")
    return p

@app.delete("/api/v1/penerbit/{penerbit_id}")
def hapus_penerbit(penerbit_id: int, db: Session = Depends(get_db)):
    if not crud.delete_penerbit(db, penerbit_id):
        raise HTTPException(status_code=404, detail="Penerbit tidak ditemukan")
    return {"message": "Penerbit berhasil dihapus"}

# ---------- BUKU ----------
@app.get("/api/v1/buku/", response_model=List[schemas.BukuOut])
def baca_buku(
    skip: int = 0,
    limit: int = 100,
    kategori_id: Optional[int] = None,
    penulis_id: Optional[int] = None,
    search: Optional[str] = None,
    db: Session = Depends(get_db)
):
    return crud.get_all_buku(db, skip, limit, kategori_id, penulis_id, search)

@app.post("/api/v1/buku/", response_model=schemas.BukuOut, status_code=201)
def tambah_buku(buku: schemas.BukuCreate, db: Session = Depends(get_db)):
    return crud.create_buku(db, buku)

@app.get("/api/v1/buku/{buku_id}", response_model=schemas.BukuOut)
def detail_buku(buku_id: int, db: Session = Depends(get_db)):
    b = crud.get_buku(db, buku_id)
    if not b:
        raise HTTPException(status_code=404, detail="Buku tidak ditemukan")
    return b

@app.put("/api/v1/buku/{buku_id}", response_model=schemas.BukuOut)
def ubah_buku(buku_id: int, buku: schemas.BukuCreate, db: Session = Depends(get_db)):
    b = crud.update_buku(db, buku_id, buku)
    if not b:
        raise HTTPException(status_code=404, detail="Buku tidak ditemukan")
    return b

@app.delete("/api/v1/buku/{buku_id}")
def hapus_buku(buku_id: int, db: Session = Depends(get_db)):
    if not crud.delete_buku(db, buku_id):
        raise HTTPException(status_code=400, detail="Buku tidak dapat dihapus (mungkin masih dipinjam)")
    return {"message": "Buku berhasil dihapus"}

# ---------- SISWA ----------
@app.get("/api/v1/siswa/", response_model=List[schemas.SiswaOut])
def baca_siswa(skip: int = 0, limit: int = 100, db: Session = Depends(get_db)):
    return crud.get_all_siswa(db, skip, limit)

@app.post("/api/v1/siswa/", response_model=schemas.SiswaOut, status_code=201)
def tambah_siswa(siswa: schemas.SiswaCreate, db: Session = Depends(get_db)):
    return crud.create_siswa(db, siswa)

@app.get("/api/v1/siswa/{siswa_id}", response_model=schemas.SiswaOut)
def detail_siswa(siswa_id: int, db: Session = Depends(get_db)):
    s = crud.get_siswa(db, siswa_id)
    if not s:
        raise HTTPException(status_code=404, detail="Siswa tidak ditemukan")
    return s

@app.put("/api/v1/siswa/{siswa_id}", response_model=schemas.SiswaOut)
def ubah_siswa(siswa_id: int, siswa: schemas.SiswaCreate, db: Session = Depends(get_db)):
    s = crud.update_siswa(db, siswa_id, siswa)
    if not s:
        raise HTTPException(status_code=404, detail="Siswa tidak ditemukan")
    return s

@app.delete("/api/v1/siswa/{siswa_id}")
def hapus_siswa(siswa_id: int, db: Session = Depends(get_db)):
    if not crud.delete_siswa(db, siswa_id):
        raise HTTPException(status_code=404, detail="Siswa tidak ditemukan")
    return {"message": "Siswa berhasil dihapus"}

# ---------- PEMINJAMAN ----------
@app.post("/api/v1/peminjaman/", response_model=schemas.PeminjamanOut, status_code=201)
def pinjam_buku(peminjaman: schemas.PeminjamanCreate, db: Session = Depends(get_db)):
    result = crud.create_peminjaman(db, peminjaman)
    if result is None:
        raise HTTPException(status_code=400, detail="Stok buku tidak mencukupi atau buku tidak ditemukan")
    return result

@app.get("/api/v1/peminjaman/", response_model=List[schemas.PeminjamanOut])
def daftar_peminjaman(
    skip: int = 0,
    limit: int = 100,
    status: Optional[str] = None,
    id_siswa: Optional[int] = None,
    db: Session = Depends(get_db)
):
    return crud.get_all_peminjaman(db, skip, limit, status, id_siswa)

@app.get("/api/v1/peminjaman/{peminjaman_id}", response_model=schemas.PeminjamanOut)
def detail_peminjaman(peminjaman_id: int, db: Session = Depends(get_db)):
    p = crud.get_peminjaman(db, peminjaman_id)
    if not p:
        raise HTTPException(status_code=404, detail="Data peminjaman tidak ditemukan")
    return p

@app.put("/api/v1/peminjaman/{peminjaman_id}/kembalikan", response_model=schemas.PeminjamanOut)
def pengembalian_buku(peminjaman_id: int, db: Session = Depends(get_db)):
    p = crud.kembalikan_buku(db, peminjaman_id)
    if not p:
        raise HTTPException(status_code=400, detail="Peminjaman tidak valid atau sudah dikembalikan")
    return p

# Untuk menjalankan: uvicorn main:app --reload
```

Dengan file ini, kita sudah memiliki API lengkap yang siap diuji coba. Mahasiswa tinggal menyalin seluruh folder, mengisi `.env`, dan menjalankan perintah `uvicorn main:app --reload`. Melalui `http://localhost:8000/docs`, mereka bisa mencoba semua endpoint.

---

### Info tambahan!!! Pembuatan Tabel Otomatis oleh SQLAlchemy

Di dalam file `main.py`, terdapat satu baris kode yang sangat penting:

```python
models.Base.metadata.create_all(bind=engine)
```

Baris ini harus dipahami oleh mahasiswa karena di sinilah keajaiban terjadi. SQLAlchemy, library yang kita gunakan untuk berkomunikasi dengan database secara objek-relasional, mampu membaca semua kelas model yang telah kita definisikan di `models.py` (seperti `Kategori`, `Buku`, `Peminjaman`, dan seterusnya). Dari kelas-kelas tersebut, SQLAlchemy mengetahui struktur tabel yang harus dibuat: nama tabel, nama kolom, tipe data, relasi, dan constraint.

Fungsi `create_all` kemudian mengirimkan perintah SQL ke server MySQL untuk membuat tabel-tabel tersebut **jika belum ada**. Artinya, ketika server FastAPI dijalankan pertama kali, semua tabel yang dibutuhkan oleh sistem perpustakaan akan langsung tersedia tanpa kita harus menulis satu baris pun perintah SQL secara manual. Inilah salah satu keunggulan menggunakan ORM (Object Relational Mapper) seperti SQLAlchemy: kita cukup fokus pada kode Python, dan urusan penerjemahan ke SQL ditangani oleh library.

Dengan demikian, dalam pembelajaran ini mahasiswa tidak perlu mengeksekusi file SQL terpisah. Cukup dengan memastikan database `perpustakaan_sekolah` sudah kosong (belum ada tabel), lalu menjalankan server, maka seluruh struktur database akan terbangun secara otomatis. Jika suatu saat kita mengubah model (misalnya menambah kolom baru), kita dapat menggunakan alat bantu seperti **Alembic** (tidak dibahas di modul ini) atau cukup menghapus database dan membiarkan `create_all` membuat ulang — tentu dengan konsekuensi data hilang.

---
## BAGIAN 6 – PENGENALAN ARSITEKTUR, MENJALANKAN SERVER, DAN UJI COBA API MELALUI SWAGGER

Selamat datang di sesi pertama praktikum Mobile Programming dengan studi kasus Sistem Perpustakaan Sekolah. Pada bagian ini Anda akan mempelajari bagaimana sebuah aplikasi Android dapat berkomunikasi dengan database eksternal melalui perantara REST API. Anda tidak akan langsung memprogram Android, melainkan akan mempersiapkan dan menjalankan server backend terlebih dahulu. Server inilah yang nantinya menjadi sumber data bagi aplikasi mobile yang akan Anda bangun di sesi‑sesi berikutnya.

### Memahami Arsitektur Tiga Lapis (Three‑Tier Architecture)

Sebelum menulis kode, penting untuk memahami arsitektur sistem yang akan kita bangun. Bayangkan sebuah perpustakaan sekolah. Di rak‑rak tersimpan banyak buku, dan di laci tersimpan catatan peminjaman. Jika petugas perpustakaan ingin mengecek apakah sebuah buku sedang dipinjam atau tidak, ia harus berjalan ke rak dan membuka catatan. Sekarang bayangkan semua data itu tersimpan di dalam komputer, dan Anda ingin membuat aplikasi di ponsel agar petugas dapat mengeceknya dari mana saja. Bagaimana caranya?

Di sinilah arsitektur tiga lapis berperan. Lapisan pertama adalah **aplikasi mobile** (Android) yang Anda bangun. Lapisan ini adalah antarmuka yang dilihat dan disentuh pengguna. Lapisan kedua adalah **REST API**, sebuah server yang menyediakan layanan data dalam format JSON melalui protokol HTTP. Lapisan ketiga adalah **database** (MySQL/MariaDB), tempat semua data disimpan secara permanen.

Aplikasi Android tidak berbicara langsung dengan database, karena database biasanya berada di server yang terpisah dan tidak memahami bahasa yang dimengerti ponsel secara langsung. Aplikasi Android mengirim permintaan (request) ke REST API, misalnya “tolong berikan daftar semua buku”. REST API kemudian menerjemahkan permintaan itu menjadi perintah database, mengambil data, mengemasnya dalam bentuk JSON, dan mengirimkannya kembali ke aplikasi. Arsitektur ini membuat aplikasi mobile menjadi ringan, data tetap aman, dan banyak aplikasi dapat mengakses database yang sama.

Di modul ini, kita akan membangun REST API menggunakan **FastAPI**, framework Python yang modern dan mudah dipelajari. Database kita menggunakan MySQL/MariaDB, dan kita akan menggunakan **SQLAlchemy** sebagai jembatan antara kode Python dan database. Anda tidak perlu khawatir jika belum terbiasa dengan Python atau SQL, karena kode backend sudah disediakan secara lengkap di **BAGIAN 5 – IMPLEMENTASI BACKEND FASTAPI**. Tugas Anda pada sesi ini adalah menuliskan kode tersebut ke dalam editor, menjalankan server, dan mengujinya melalui antarmuka dokumentasi otomatis bernama Swagger.

### Persiapan Lingkungan Kerja

Sebelum mulai menulis kode, pastikan komputer Anda telah terpasang perangkat lunak berikut:

1. **Python** versi 3.9 atau lebih baru. Anda dapat mengunduhnya dari python.org. Saat instalasi, centang opsi “Add Python to PATH”.
2. **MySQL atau MariaDB** yang sudah berjalan. Anda bisa menggunakan paket XAMPP, Laragon, atau docker. Pastikan Anda dapat mengakses phpMyAdmin atau MySQL client untuk membuat database kosong.
3. **Visual Studio Code** atau editor teks lainnya untuk menulis kode Python.

Langkah‑langkah persiapan:

- Buatlah sebuah folder baru di tempat yang mudah dijangkau, beri nama `perpustakaan_api`. Folder ini akan menampung seluruh proyek backend kita.
- Buka terminal atau command prompt, lalu arahkan ke folder `perpustakaan_api` tersebut.
- Buat *virtual environment* Python dengan perintah:

  ```bash
  python -m venv venv
  ```

  Virtual environment berguna untuk mengisolasi *package* yang kita butuhkan agar tidak bentrok dengan proyek lain.

- Aktifkan virtual environment:

  - **Windows**: `venv\Scripts\activate`
  - **Mac/Linux**: `source venv/bin/activate`

  Setelah berhasil, Anda akan melihat nama `(venv)` di awal baris terminal.

- Di dalam folder `perpustakaan_api`, buat sebuah file baru bernama `requirements.txt`. Salin isi berikut ke dalamnya (daftar ini juga tersedia di BAGIAN 5.2):

  ```
  fastapi==0.115.0
  uvicorn[standard]==0.30.6
  sqlalchemy==2.0.35
  pymysql==1.1.1
  python-dotenv==1.0.1
  ```

  Simpan file tersebut. Lalu, jalankan perintah berikut untuk menginstalnya:

  ```bash
  pip install -r requirements.txt
  ```

  Proses ini akan mengunduh dan memasang FastAPI, Uvicorn (server ASGI), SQLAlchemy, driver PyMySQL, dan library untuk membaca file konfigurasi `.env`.

- Selanjutnya, buat sebuah file baru bernama `.env` (hanya ekstensi, tanpa nama). Di dalamnya, tuliskan URL koneksi database MySQL Anda. Contohnya:

  ```
  DATABASE_URL=mysql+pymysql://root:@localhost:3306/perpustakaan_sekolah
  ```

  Sesuaikan `root` dan password jika server MySQL Anda memiliki kredensial berbeda. Nama database yang kita gunakan adalah `perpustakaan_sekolah`. Sekarang buka phpMyAdmin atau MySQL client, lalu buat database kosong dengan nama tersebut. Tidak perlu membuat tabel apa pun karena nanti akan dibuat otomatis.

### Menulis Kode Backend Sesuai Panduan BAGIAN 5

Sekarang Anda akan mengetik kode backend. Buka **BAGIAN 5 – IMPLEMENTASI BACKEND FASTAPI** di modul ini. Di sana telah disediakan kode lengkap untuk lima file Python yang akan menjadi server kita. Anda diminta untuk menulis ulang kode tersebut di editor Anda masing‑masing, satu per satu, mengikuti urutan yang disarankan. Mengetik sendiri akan membantu Anda memahami setiap baris meskipun belum menguasai Python sepenuhnya.

Berikut file‑file yang harus dibuat (semua berada di dalam folder `perpustakaan_api`):

1. **`database.py`** — Salin kode lengkap dari subbab 5.3. File ini mengatur koneksi ke database menggunakan SQLAlchemy. Ia membaca URL dari `.env`, membuat *engine*, dan menyediakan *session* database yang akan dipakai oleh setiap endpoint.

2. **`models.py`** — Salin kode dari subbab 5.4. Di sinilah kita mendeskripsikan struktur tabel database dalam bentuk kelas Python. Anda akan menjumpai kelas `Kategori`, `Buku`, `Siswa`, `Peminjaman`, dan lain-lain. Perhatikan adanya *relationship* yang menghubungkan antar kelas, misalnya `Buku` dengan `Kategori` melalui *foreign key*.

3. **`schemas.py`** — Salin kode dari subbab 5.5. File ini berisi definisi bentuk data JSON yang diterima dan dikirim oleh API. Setiap kelas Pydantic di sini akan memvalidasi data yang masuk dan membantu menampilkan data keluar dengan format yang konsisten.

4. **`crud.py`** — Salin kode lengkap dari subbab 5.6. Di sinilah logika bisnis dan operasi database ditulis. Fungsi‑fungsi seperti `create_buku`, `kembalikan_buku`, dan perhitungan denda akan Anda temukan di sini. Meskipun tampak panjang, kode ini terstruktur rapi: setiap entitas memiliki fungsi dasar (create, read, update, delete) ditambah fungsi khusus untuk peminjaman.

5. **`main.py`** — Salin kode terakhir dari subbab 5.7. File ini adalah jantung server FastAPI. Di dalamnya kita mendaftarkan semua endpoint (route), menghubungkannya dengan fungsi di `crud.py`, dan menambahkan penanganan error.

Saat menyalin `main.py`, Anda akan melihat baris:

```python
models.Base.metadata.create_all(bind=engine)
```

Baris ini sangat penting. SQLAlchemy akan membaca seluruh model yang sudah didefinisikan di `models.py`, lalu secara otomatis menghasilkan dan mengeksekusi perintah SQL untuk membuat tabel‑tabel di database `perpustakaan_sekolah`. Inilah alasan mengapa Anda tidak perlu menulis perintah SQL `CREATE TABLE` secara manual. Setiap kali server dijalankan, jika tabel belum ada maka akan dibuatkan; jika sudah ada, tidak akan diubah. Kemudahan ini memungkinkan kita fokus pada kode Python tanpa perlu menghafal sintaks SQL yang rumit.

Pastikan seluruh kode sudah diketik dengan benar, tanpa kesalahan indentasi maupun ejaan. Warna sintaks di editor akan membantu Anda mendeteksi kesalahan.

### Menjalankan Server dan Melihat Dokumentasi Swagger

Setelah kelima file selesai dibuat, saatnya menjalankan server. Buka terminal di folder `perpustakaan_api` (pastikan virtual environment masih aktif) dan ketik:

```bash
uvicorn main:app --reload
```

Perintah ini memulai server Uvicorn yang akan menjalankan aplikasi FastAPI kita. Opsi `--reload` membuat server otomatis restart setiap kali ada perubahan kode, sangat membantu selama pengembangan.

Jika tidak ada error, Anda akan melihat pesan seperti:

```
INFO:     Uvicorn running on http://127.0.0.1:8000
INFO:     Application startup complete.
```

Buka browser dan arahkan ke alamat:

```
http://localhost:8000/docs
```

Halaman yang muncul adalah **Swagger UI**, dokumentasi interaktif yang dibuat otomatis oleh FastAPI. Di sisi kiri Anda akan melihat daftar semua endpoint yang tersedia, dikelompokkan berdasarkan entitas: Kategori, Penulis, Penerbit, Buku, Siswa, dan Peminjaman. Klik salah satu endpoint untuk membuka detailnya. Swagger menampilkan metode HTTP yang digunakan, contoh request body, dan response yang diharapkan. Bahkan Anda dapat langsung mencoba mengirim request dari sana!

### Uji Coba API melalui Swagger

Mari kita lakukan pengujian sederhana untuk memastikan API berfungsi. Tujuan pengujian ini adalah untuk memahami alur request‑response dan melihat langsung data yang akan dikonsumsi oleh aplikasi Android nanti.

**1. Menambah kategori**
Cari endpoint `POST /api/v1/kategori/`. Klik, lalu klik tombol “Try it out”. Di bagian *Request body*, masukkan JSON berikut:

```json
{
  "nama": "Fiksi"
}
```

Klik “Execute”. Anda akan melihat response dengan status code 201, yang berarti data berhasil dibuat. Response body akan berisi objek kategori lengkap dengan `id` yang dihasilkan oleh database.

**2. Melihat semua kategori**
Coba endpoint `GET /api/v1/kategori/`. Klik “Execute” tanpa perlu mengisi parameter. Anda akan mendapatkan array yang berisi kategori “Fiksi” tadi.

**3. Melengkapi data master**
Lakukan hal serupa untuk menambahkan beberapa penulis, penerbit, dan siswa. Contoh untuk penulis:

```json
{
  "nama": "Andrea Hirata",
  "asal": "Indonesia"
}
```

Contoh untuk penerbit:

```json
{
  "nama": "Bentang Pustaka",
  "kota": "Yogyakarta"
}
```

Dan untuk siswa:

```json
{
  "nis": "12345",
  "nama": "Budi Santoso",
  "kelas": "X-A",
  "nomor_telepon": "08123456789"
}
```

Buatlah setidaknya dua penulis, dua penerbit, tiga kategori, dan tiga siswa agar data cukup untuk pengujian peminjaman nanti.

**4. Menambah buku**
Gunakan endpoint `POST /api/v1/buku/`. Isi request body seperti berikut (sesuaikan `id_kategori`, `id_penerbit`, dan `id_penulis` dengan id yang sudah Anda dapatkan dari langkah sebelumnya):

```json
{
  "judul": "Laskar Pelangi",
  "isbn": "978-979-3062-79-2",
  "tahun_terbit": 2005,
  "stok": 3,
  "id_kategori": 1,
  "id_penerbit": 1,
  "id_penulis": [1]
}
```

Perhatikan bahwa `id_penulis` dikirim dalam bentuk array, karena satu buku bisa memiliki banyak penulis. Setelah berhasil, coba `GET /api/v1/buku/`. Anda akan melihat buku beserta detail kategori, penerbit, dan penulisnya langsung tersemat dalam response. Ini dimungkinkan karena di model kita menggunakan `lazy='selectin'` dan di skema `BukuOut` kita menyertakan relasi tersebut.

**5. Melakukan peminjaman**
Sekarang saatnya menguji proses inti. Buka endpoint `POST /api/v1/peminjaman/`. Masukkan:

```json
{
  "id_siswa": 1,
  "id_buku": 1,
  "tanggal_pinjam": "2026-05-11"
}
```

Response akan menunjukkan data peminjaman dengan `tanggal_jatuh_tempo` otomatis tujuh hari setelah tanggal pinjam, dan `status` “dipinjam”. Stok buku dengan id 1 akan berkurang satu. Coba buka kembali `GET /api/v1/buku/1` untuk memverifikasi.

**6. Menangani error stok habis**
Coba kirim peminjaman lagi dengan buku yang sama hingga stok habis. Ketika stok sudah nol, endpoint akan mengembalikan status code 400 dengan detail “Stok buku tidak mencukupi”. Ini adalah validasi yang sudah ditulis di fungsi `create_peminjaman`.

**7. Mengembalikan buku**
Gunakan endpoint `PUT /api/v1/peminjaman/{id}/kembalikan`. Masukkan id peminjaman yang masih aktif. System akan mengisi `tanggal_kembali` dengan tanggal hari ini, dan menghitung denda jika terlambat. Karena kita meminjam tanggal 11 Mei 2026 dan jatuh tempo 18 Mei, jika hari ini (saat pengujian) sudah melewati tanggal tersebut, denda akan muncul. Anda bisa mengubah `tanggal_pinjam` menjadi tanggal yang sudah lewat untuk menguji perhitungan denda.

**8. Melihat daftar peminjaman**
Akses `GET /api/v1/peminjaman/`. Anda akan melihat semua data peminjaman lengkap dengan data siswa dan buku. Gunakan query parameter `?status=dipinjam` untuk menyaring yang masih aktif, atau `?id_siswa=1` untuk melihat histori peminjaman seorang siswa.

### Memahami Interaksi End‑to‑End

Dengan serangkaian uji coba di atas, Anda telah menyaksikan bagaimana data mengalir dari request HTTP, diproses oleh Python, disimpan ke database, dan dikembalikan sebagai JSON yang rapi. Inilah yang akan dilakukan oleh aplikasi Android Anda nanti: aplikasi akan mengirim request serupa dan menampilkan response di layar ponsel.

Swagger memungkinkan Anda menguji API tanpa harus menulis kode client terlebih dahulu. Fitur ini sangat membantu dalam pengembangan karena Anda bisa memvalidasi logika bisnis—seperti pengurangan stok otomatis dan kalkulasi denda—sebelum masuk ke pemrograman Android. Pastikan Anda benar‑benar memahami setiap endpoint, parameter yang dibutuhkan, dan bentuk respons yang dihasilkan.

### Penutup Sesi Pertama

Pada sesi ini Anda telah berhasil:

- Menyiapkan lingkungan Python dan MySQL,
- Menulis kode backend FastAPI lengkap dari panduan BAGIAN 5,
- Menjalankan server dan mengakses dokumentasi Swagger,
- Menguji seluruh operasi CRUD dasar serta simulasi peminjaman dan pengembalian buku.

Pengalaman ini adalah fondasi penting sebelum kita melangkah ke pengembangan aplikasi Android di sesi berikutnya. Simpan folder proyek backend Anda dengan aman; server ini akan terus digunakan selama praktikum. Jika ada kendala, periksa kembali setiap file apakah sudah sesuai dengan kode di BAGIAN 5, dan pastikan database `perpustakaan_sekolah` sudah dibuat di MySQL.


