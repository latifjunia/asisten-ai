# Tugas Akhir Cloud Computing 2026: Asisten AI

Nama: Latif Junia Angreani   NPM: 23670052

Aplikasi web berbasis AI yang berjalan di Docker.

| No | Skill | Layanan | Endpoint |
|---|---|---|---|
| 1 | Chatbot LLM (wajib) | Groq, gpt-oss-120b | `/api/chat` |
| 2 | Audio ke teks | Groq Whisper | `/api/transkrip` |
| 3 | Terjemahan multi bahasa | Groq LLM | `/api/terjemah` |
| 4 | Teks ke audio | gTTS | `/api/suara` |
| 5 | Gambar ke teks (caption dan OCR) | Groq, Qwen vision | `/api/gambar` |

```
[Browser] -> [container asisten-ai : FastAPI] --HTTPS--> [Groq API]
                                              --HTTPS--> [Google TTS]
```

## 1. Buat API key
Buka https://console.groq.com/keys, login, klik **Create API Key**, lalu salin key (diawali `gsk_`).
Jangan bagikan key dan jangan unggah ke chat AI atau GitHub.

## 2. Ekstrak dan buka terminal
Ekstrak zip, buka terminal di folder `asisten-ai`, lalu cek isinya dengan `ls`.

## 3. Buat file .env
```bash
cp .env.example .env          # Linux / macOS / Git Bash
Copy-Item .env.example .env   # Windows PowerShell
```
Isi `GROQ_API_KEY` tanpa tanda kutip dan tanpa spasi di sekitar `=`.

## 4. Jalankan
```bash
docker compose up -d --build
docker compose ps
```
STATUS `asisten-ai` harus **Up**. Cek http://localhost:8000/health.
Jika port 8000 dipakai `notulen-app`, jalankan `docker compose down` di folder proyek itu.

## 5. Pengujian
Buka http://localhost:8000 lalu isi tabel ini.

| Skill | Skenario uji | Hasil yang diharapkan | Berhasil? |
|---|---|---|---|
| Chat | Kasi pertanyaan | Bot menjawab | Berhasil |
| Audio ke teks | Unggah rekaman 1 menit | Transkrip sesuai | Berhasil |
| Terjemah | Indonesia ke Inggris | Arti tetap sama | Berhasil |
| Teks ke audio | Teks | Audio terputar | Berhasil |
| Gambar ke teks | Gambar bertulisan | Teks terbaca | Berhasil |

Batas ukuran: audio 24 MB, gambar 3 MB, teks 5000 karakter.

## Perintah berguna dan masalah umum
```bash
docker compose logs -f app   # lihat log
docker compose up -d         # muat ulang setelah mengubah .env
docker compose down          # hentikan
```
| Masalah | Solusi |
|---|---|
| Error 401 | API key salah |
| Error 429 | Tunggu 1 menit |
| Model not found | Ganti nama model di `.env` sesuai https://console.groq.com/docs/models |

