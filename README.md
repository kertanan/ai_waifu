# AI Waifu — Sakura & Yiyi

Teman virtual berbasis LLM lokal. Kamu bisa ngobrol lewat teks atau suara, lalu Sakura (tsundere) menjawab dalam bahasa Jepang dengan suara dan avatar yang bergerak, baik 3D (VRM) maupun 2.5D (Live2D).

## Fitur

- **Chat teks dan voice chat.** Suara dari mikrofon ditranskripsi Whisper (`base`, berjalan di CPU).
- **LLM lokal** lewat LM Studio (default `qwen/qwen3-4b-2507`). Kepribadian Sakura dibaca dari `source/system_prompt.txt` setiap kali chat, jadi perubahan prompt tidak perlu restart.
- **Suara Jepang.** GPT-SoVITS (model `char001`) sebagai pilihan utama, VOICEVOX sebagai cadangan otomatis kalau SoVITS mati.
- **Teks muncul dulu, suara menyusul.** Audio dibuat di latar belakang lewat antrean, jadi balasan tidak menunggu TTS selesai.
- **Dua karakter yang bisa ditukar:** Sakura (3D, Three.js + VRM) dan Yiyi (2.5D, PixiJS + Live2D). Karakter VRM sendiri bisa ditambah lewat tombol **+ Tambah karakter**.
- **Pencatat keuangan.** Pesan bernada pemasukan, pengeluaran, atau cek saldo disimpan ke SQLite (`database.db`), lalu dijawab Sakura.
- **Tampilan HP.** Layout responsif untuk lebar layar 640px ke bawah.

## Cara kerja

```mermaid
flowchart LR
    B["Browser / HP"] -->|"teks atau suara"| API["api_server.py<br/>FastAPI :8080"]
    API -->|"suara"| W["Whisper base<br/>(CPU)"]
    API -->|"chat/completions"| L["LM Studio :1234"]
    API -->|"intent keuangan"| DB[("database.db<br/>SQLite")]
    API -->|"teks Jepang"| T["GPT-SoVITS :9880"]
    T -.->|"cadangan"| V["VOICEVOX :50021"]
    API -->|"teks + audio_id"| B
```

1. Frontend mengirim teks ke `POST /api/chat`, atau rekaman mikrofon ke `POST /api/voice-chat` (Whisper mengubahnya jadi teks dulu).
2. Server mengecek intent keuangan. Kalau cocok, pesan dijawab dari database. Kalau tidak, teks dikirim ke LM Studio.
3. Server langsung membalas dengan teks dan sebuah `audio_id`. Suara dibuat di latar belakang.
4. Frontend memanggil `GET /api/audio/{audio_id}` sampai audio siap, lalu memutarnya. Model Live2D ikut bergerak mengikuti suara (lip-sync).

## Mulai cepat

### Prasyarat

| Kebutuhan | Keterangan |
|---|---|
| Python 3.10+ | Runtime backend |
| [FFmpeg](https://ffmpeg.org/) | Dibutuhkan Whisper untuk membaca audio |
| [LM Studio](https://lmstudio.ai/) | Aktifkan **Local Server** (port 1234) dan muat modelnya |
| [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) | Opsional tetapi disarankan, port 9880. Model suara ada di `voice_model/char001/output` (tidak ikut repo) |
| [VOICEVOX](https://voicevox.hiroshiba.jp/) | Suara cadangan, port 50021. Wajib kalau tidak memakai GPT-SoVITS |
| Node.js 22+ dan Chrome | Hanya untuk uji tampilan HP |

> Pengembangan dilakukan di laptop RTX 2050 (4 GB VRAM). LLM sengaja dijalankan di CPU (`--gpu off`) supaya GPT-SoVITS muat di GPU.

### Langkah

```bash
git clone https://github.com/kertanan/ai_waifu.git
cd ai_waifu

python -m venv .venv
.venv\Scripts\activate          # Windows. Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt

copy .env.example .env          # Linux/macOS: cp .env.example .env
python api_server.py
```

Buka http://localhost:8080. Saat pertama kali jalan, Whisper mengunduh model `base` (±150 MB).

Sebelum menjalankan server, pastikan LM Studio sudah menyala dengan model terpasang, dan GPT-SoVITS atau VOICEVOX sudah aktif.

## Konfigurasi (`.env`)

Salin dari `.env.example`. Variabel yang dibaca kode saat ini:

| Variabel | Default | Fungsi |
|---|---|---|
| `LM_STUDIO_URL` | `http://127.0.0.1:1234/v1/chat/completions` | Alamat API LM Studio |
| `LM_STUDIO_MODEL` | `qwen/qwen3-4b-2507` | Model LLM. Ganti model cukup lewat sini |
| `LM_API_TOKEN` | kosong | Token API LM Studio, kalau dipakai |
| `LLM_MAX_ATTEMPTS` | `3` | Berapa kali mencoba lagi kalau balasan LLM kosong |
| `TTS_ENGINE` | `sovits` | `sovits` (cadangan otomatis ke VOICEVOX) atau `voicevox` |
| `SOVITS_URL` | `http://127.0.0.1:9880` | Alamat GPT-SoVITS |
| `SOVITS_MODEL_DIR` | `voice_model/char001/output` | Folder bobot model suara |
| `SOVITS_TEXT_LANG` | `ja` | Bahasa teks untuk SoVITS |
| `SOVITS_RETRY_SEC` | `60` | Setelah SoVITS gagal, dilewati sekian detik sebelum dicoba lagi |
| `VOICEVOX_URL` | `http://127.0.0.1:50021` | Alamat VOICEVOX |
| `ALLOWED_ORIGINS` | `http://localhost:8080,http://127.0.0.1:8080` | Origin yang boleh memanggil API (CORS), pisahkan dengan koma |

Catatan:

- `API_HOST` dan `API_PORT` ada di `.env.example`, tetapi **belum dibaca** `api_server.py`. Host `127.0.0.1` dan port `8080` tertulis langsung di baris `uvicorn.run(...)`.
- `VOICEVOX_SPEAKER_ID` juga belum dibaca. Speaker VOICEVOX saat ini diatur lewat parameter `speaker_jp` (default `14`) di `speech/voicefox.py`.
- `FLASK_*`, `EMBEDDING_MODEL`, dan `VTUBE_STUDIO_TOKEN_PATH` dipakai modul opsional (lihat [Eksperimen lama](#eksperimen-lama)).
- `.env` dan `token.txt` berisi data pribadi dan masuk `.gitignore`. Jangan di-commit.

## API

| Method dan path | Fungsi |
|---|---|
| `POST /api/chat` | Kirim pesan teks |
| `POST /api/voice-chat` | Kirim rekaman suara (`multipart/form-data`, field `audio`) |
| `GET /api/audio/{audio_id}` | Tunggu audio balasan sampai siap (maksimal 120 detik) |
| `POST /api/chat_db` | Jalur pencatat keuangan (body `{"teks": "..."}`) |
| `GET /audio/replies/{audio_id}.wav` | File audio balasan. Dihapus otomatis setelah 1 jam |
| `GET /` | Frontend |

Contoh:

```bash
curl -s http://127.0.0.1:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"chat": "Halo Sakura!", "number": 0}'
```

```json
{
  "balasan": "……ふん、来たのね。べ、別に待ってたわけじゃないんだからね！",
  "audio": null,
  "audio_id": "3f9c0e5a7b1d4c2e8a6f1b2c3d4e5f60",
  "audio_wait": "/api/audio/3f9c0e5a7b1d4c2e8a6f1b2c3d4e5f60"
}
```

Lalu ambil audionya:

```bash
curl -s http://127.0.0.1:8080/api/audio/3f9c0e5a7b1d4c2e8a6f1b2c3d4e5f60
# {"ready": true, "url": "/audio/replies/3f9c0e5a7b1d4c2e8a6f1b2c3d4e5f60.wav"}
```

`ready: false` berarti TTS gagal atau belum selesai sampai batas waktu. Teks balasan tetap bisa dipakai.

Contoh `balasan` dan `audio_id` di atas hanya ilustrasi bentuk responsnya.

## Struktur proyek

```
.
├── api_server.py              # Entry point: server FastAPI (chat, voice chat, audio, file statis)
├── requirements.txt
├── .env.example               # Template konfigurasi
├── wrangler.jsonc             # Cloudflare Workers: aset statis dari dist/
│
├── frontend/                  # Web UI (disajikan backend, dan di-deploy ke Cloudflare)
│   ├── index.html             #   Chat, Live2D (Yiyi), tata letak HP
│   ├── app.js                 #   Model 3D VRM (Three.js)
│   ├── sakura_animations.js   #   Pose dan animasi Sakura 3D
│   ├── custom_character.js    #   Tombol "+ Tambah karakter" (.vrm + .vrma)
│   ├── style.css
│   └── _headers               #   Header keamanan untuk Cloudflare
│
├── LLM/llm_config.py          # URL, model, sampling, dan pembersih balasan LLM
├── source/                    # system_prompt.txt (kepribadian Sakura) dan teks sumber lain
├── speech/voicefox.py         # TTS: GPT-SoVITS dengan cadangan VOICEVOX
├── db_connect/db_connect.py   # Intent keuangan + SQLite (database.db)
├── Character/                 # Model avatar: OG/sakura_.vrm (3D) dan PinkHair_workshop_*/ (Live2D)
├── Assets/                    # Thumbnail, animasi, latar
├── 3d model/                  # Model 3D mentah dan animasi dasar
├── voicefox_source/           # Sampel suara; audio balasan masuk ke replies/ (otomatis)
│
├── tools/
│   ├── build_pages.sh         #   Build frontend ke dist/ untuk Cloudflare
│   ├── install_service.ps1    #   Pasang backend sebagai Windows Service (NSSM)
│   ├── llm_watchdog.ps1       #   Pengawas LM Studio (service AIWaifuLLM)
│   ├── start_sovits_api.bat   #   Menjalankan GPT-SoVITS
│   └── mobile_probe.mjs       #   Uji tampilan HP lewat emulasi Chrome
├── tests/                     # Tes pytest
├── docs/tutorials/            # Tutorial lengkap (sakura-tutorial.md)
│
├── WORKFLOW.md                # Kondisi proyek terbaru dan cara kerja per komponen
├── DEPLOYMENT_ARCHITECTURE.md # Rencana akses online dan server
└── TODO.md                    # Daftar tugas
```

Tidak ikut repo (ada di `.gitignore`): `.env`, `token.txt`, `database.db`, `voice_model/`, `logs/`, `dist/`, `voicefox_source/replies/`, dan venv.

### Eksperimen lama

Folder-folder ini belum tersambung ke alur chat utama:

| Folder | Isi |
|---|---|
| `memory_manager/`, `LLM/intent_classifier.py` | Pipeline memori dan klasifikasi intent. Kodenya di akhir `api_server.py` belum pernah jalan |
| `data/Faiss_Vector.py` | Pencarian semantik dengan FAISS |
| `translator/` | Terjemahan Indonesia ke Jepang (`deep-translator`) |
| `Backend/`, `LLM/brain.py`, `go.mod` | Percobaan backend alternatif (Flask dan Go) |
| `Artificial_Intelligencce(traning)/` | Kontrol VTube Studio lewat `pyvts` |
| `speach_to_text/`, `convert_file/`, `SWG Collector/`, `tools/finetune/` | Skrip pendukung dan eksperimen (fine-tune sudah dihentikan, Sakura memakai model dasar + system prompt) |

## Karakter

| | Sakura | Yiyi |
|---|---|---|
| Jenis | 3D (VRM 1.0) | 2.5D (Live2D Cubism 4) |
| Renderer | Three.js + `@pixiv/three-vrm` | PixiJS 6.5 + `pixi-live2d-display` |
| Model | `Character/OG/sakura_.vrm` | `Character/PinkHair_workshop_*/` |
| Animasi | Idle, lambaian, pose tsundere sesuai balasan | Gerak model Live2D |
| Lip-sync | Belum | Ya |

Ganti karakter lewat thumbnail di sidebar (`window.switchCharacter('2d' | '3d')`). Tombol **+ Tambah karakter** memuat file `.vrm` dan `.vrma` dari perangkatmu. Hasilnya disimpan di browser, dan dihapus dari konsol dengan `window.removeCustomCharacter()`.

## Deploy

Frontend dan backend berjalan terpisah:

- **Frontend** adalah situs statis di Cloudflare Workers. Cloudflare membangunnya otomatis dari branch `main`.
- **Backend** berjalan di laptop sendiri (butuh GPU/CPU untuk LLM dan TTS), lalu diekspos lewat HTTPS.

### Frontend ke Cloudflare

Pengaturan build:

| Pengaturan | Nilai |
|---|---|
| Build command | `sh tools/build_pages.sh` |
| Output directory | `dist` |
| `SKIP_DEPENDENCY_INSTALL` | `1` (jangan install dependensi Python/Node) |
| `SAKURA_API_URL` | Alamat HTTPS backend, tanpa `/` di akhir |

Skrip build menyalin `frontend/`, `Character/`, dan aset yang dibutuhkan ke `dist/`, lalu menyisipkan `SAKURA_API_URL` ke `index.html`. Kalau variabel itu kosong, build memberi peringatan dan chat tidak akan jalan.

Karena frontend dan backend beda domain, tambahkan alamat situs Cloudflare-mu ke `ALLOWED_ORIGINS` di `.env` backend, lalu restart service.

### Backend sebagai service Windows

Supaya `api_server.py` menyala sendiri dan hidup lagi kalau berhenti, pasang sebagai service dengan [NSSM](https://nssm.cc/). Jalankan PowerShell **sebagai Administrator**:

```powershell
powershell -ExecutionPolicy Bypass -File tools\install_service.ps1 -NssmPath "C:\path\ke\nssm.exe" -Python "C:\path\ke\python.exe"
```

Service bernama `AIWaifuBackend`, lognya di `logs/api_server.log`. Tambahkan `-Uninstall` untuk menghapusnya.

### Akses dari HP

Browser HP hanya mengizinkan mikrofon lewat HTTPS. Dengan Tailscale:

```bash
tailscale serve --bg 8080     # hanya perangkat di tailnet-mu
tailscale funnel --bg 8080    # alamat publik di internet
```

Rencana lengkap (termasuk Cloudflare Tunnel dan server GPU) ada di [DEPLOYMENT_ARCHITECTURE.md](DEPLOYMENT_ARCHITECTURE.md). Port `1234`, `9880`, dan `50021` tidak boleh ikut diteruskan keluar.

## Pengujian

```bash
# Backend
python -m pytest tests/test_db_connect.py tests/test_api_chat_payload.py -q

# Tampilan HP (butuh Node 22+ dan Chrome)
node tools/mobile_probe.mjs <url> out.png 375 812 18000
```

Hindari kata keuangan (beli, bayar, gajian) saat mencoba chat langsung, karena pesannya ikut ditulis ke `database.db`.

## Pemecahan masalah

| Gejala | Yang dicek |
|---|---|
| "Koneksi ke LM Studio gagal" | Local Server LM Studio aktif di port 1234 dan modelnya sudah dimuat (bukan hanya diunduh). Kalau tetap gagal, pastikan proxy sistem tidak mencegat `127.0.0.1` (set `NO_PROXY=127.0.0.1,localhost`) |
| Teks muncul tetapi tanpa suara | Jalankan GPT-SoVITS atau VOICEVOX. Setelah SoVITS gagal, ia dilewati selama `SOVITS_RETRY_SEC` detik dan server memakai VOICEVOX |
| Voice chat gagal | FFmpeg terpasang, `python-multipart` terpasang, dan yang terpasang adalah paket `openai-whisper` (bukan `whisper`). Di HP, mikrofon butuh HTTPS |
| Model Live2D atau VRM tidak muncul | Cek path di `Character/` dan Console browser (F12) |
| Port 8080 sudah dipakai | `netstat -ano \| findstr :8080`. Port tertulis di `api_server.py`, bukan di `.env` |
| Chat dari situs Cloudflare gagal | `SAKURA_API_URL` kosong atau salah. Alamat situs Cloudflare-nya juga harus ada di `ALLOWED_ORIGINS` backend, kalau tidak browser memblokir panggilannya |
| Teks Jepang rusak di konsol Windows | Set `PYTHONUTF8=1` |

## Status dan batasan

- **Belum ada autentikasi.** Siapa pun yang tahu alamat backend yang terbuka ke publik bisa mengobrol, dan `/api/chat_db` menulis ke database. Lindungi dulu sebelum dibagikan (misalnya Tailscale `serve` atau Cloudflare Access).
- Sakura 3D belum punya lip-sync. Memori percakapan belum tersambung ke chat.
- LLM dan TTS memproses satu per satu, jadi chat yang masuk bersamaan harus mengantre di GPU 4 GB.
- Rencana berikutnya: reaksi Sakura saat kamu error di terminal atau VS Code, router untuk pertanyaan coding, dan pemisahan gateway dan worker. Detailnya di [TODO.md](TODO.md).

## Dokumentasi lanjutan

- [docs/tutorials/sakura-tutorial.md](docs/tutorials/sakura-tutorial.md): tutorial langkah demi langkah, dari chat pertama sampai deploy online
- [WORKFLOW.md](WORKFLOW.md): kondisi proyek terbaru dan penjelasan per komponen
- [DEPLOYMENT_ARCHITECTURE.md](DEPLOYMENT_ARCHITECTURE.md): rencana akses online dan server
- [TODO.md](TODO.md): daftar pekerjaan

## Kredit

[LM Studio](https://lmstudio.ai/), [Qwen](https://huggingface.co/Qwen), [OpenAI Whisper](https://github.com/openai/whisper), [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS), [VOICEVOX](https://voicevox.hiroshiba.jp/) (ikuti ketentuan kredit suaranya), [PixiJS](https://pixijs.com/), [pixi-live2d-display](https://github.com/guansss/pixi-live2d-display), [Three.js](https://threejs.org/), [@pixiv/three-vrm](https://github.com/pixiv/three-vrm).

Dibuat oleh Ferdy. *"Bukan berarti aku membuatnya untukmu ya, Tuan!"*
