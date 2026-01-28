# SmartShopper Assignment

Panduan setup dan menjalankan project ini:

## 1. Membuat Virtual Environment (venv)

Buka terminal di folder project, lalu jalankan:

```
python -m venv venv
```

Aktifkan venv:
- **Windows:**
  ```
  venv\Scripts\activate
  ```
- **Mac/Linux:**
  ```
  source venv/bin/activate
  ```

## 2. Install Requirements

Setelah venv aktif, install dependencies:

```
pip install -r requirements.txt
```

## 3. Membuat File .env

Buat file `.env` di root folder project. Isi dengan variabel environment yang dibutuhkan, contoh:

```
MONGODB_URI=mongodb://localhost:27017
SECRET_KEY=your_secret_key
# Tambahkan variabel lain sesuai kebutuhan aplikasi
```

## 4. Menjalankan Aplikasi dengan FastAPI Web

Jalankan aplikasi web (misal menggunakan FastAPI dan uvicorn):

```
uvicorn shop_agent.agent:app --reload
```

- Pastikan path `shop_agent.agent:app` sesuai dengan lokasi objek `app` di project Anda.
- Akses aplikasi di browser melalui: http://localhost:8000

---

**Catatan:**
- Pastikan Python sudah terinstall di komputer Anda.
- Jika ada error dependency, pastikan sudah mengaktifkan venv sebelum install dan run.
