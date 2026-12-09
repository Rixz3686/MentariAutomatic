# Changelog

Semua perubahan penting pada **MENTARI MOD** didokumentasikan di file ini.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/id/1.1.0/) dan
[Semantic Versioning](https://semver.org/lang/id/).

## [3.0.1] - 2026-12-09

### Ditambahkan
- **Pengurutan tab Forum (mata kuliah)**: kartu **mata kuliah** di panel Forum
  kini dirapikan otomatis — mata kuliah yang **belum dikerjakan** tampil paling
  atas, lalu diurutkan **alfabetis** (locale `id`, mendukung angka).
  **Isi pertemuan tidak diubah**; urutannya tetap seperti render asli.
- Content script baru `src/content/forumSort.js` yang hanya menata ulang kartu
  `.mt-course` hasil render `token.js` (tanpa menyentuh kode ter-obfuscate),
  memakai `MutationObserver` + debounce, dan aman terhadap render ulang SPA.

### Diubah
- `manifest.json`: `src/content/forumSort.js` didaftarkan pada content script
  `mentari.unpam.ac.id` (dijalankan paling akhir).
- `src/background/serviceWorker.js`: `forumSort.js` ditambahkan ke
  `MENTARI_ACTIVE_SCRIPTS` agar ikut ter-inject saat navigasi SPA.

### Diperbaiki
- `src/content/aiClient.js` & `src/background/serviceWorker.js`: cegah rekursi
  tak terbatas pada fallback `preferStream: true`, tolak `AbortError` saat
  stream dibatalkan (`ERROR { aborted: true }`), tangani `{ error }` tertanam
  pada SSE/JSON fallback sebagai `retryable: false`, pertahankan cache
  `streamUnsupportedEndpoints` saat retry 400/422, teruskan `partial`/`config`,
  dan perketat validasi `sender.id` pada port stream.
- `src/content/mentariFetchGuard.js`: dukung instance `URL` pada `fetch()`,
  persempit `rootObserver`, dan pastikan `notifyPopupOpened()` hanya terpanggil
  saat panel aktif.
- `src/content/forumSort.js`: prioritaskan `.mt-chip.todo` / `.mt-chip.ok`,
  abaikan frasa negasi seperti `"Belum selesai"` / `"Belum terjawab"`, dan
  batasi `MutationObserver` ke `#forum-tab-tab`.
- `src/content/kuisioner.js`, `content.js`, `apiKeyManager.js`, `home.js`:
  perbaiki `pendingHref` antar-rute SPA, pulihkan tombol popup yang dibatalkan,
  amankan penyisipan tombol header MUI, batalkan timer pengingat API key saat
  sudah tersimpan, dan tambahkan batas waktu 15 detik pada `bodyObs`.

## [3.0.0] - 2026-12-08

### Ditambahkan
- Popup **Mentari Mod** dengan tab Forum, Riwayat, Mahasiswa, dan Pengaturan.
- Pelacakan forum, quiz, dan kuesioner yang belum selesai dari semua pertemuan.
- Riwayat balasan forum per mata kuliah, diambil langsung dari server MENTARI.
- Smart Kuesioner (AI + heuristik semantik lokal) dan **QuickSurvey**
  (Isi Otomatis Cerdas, Bintang 1–5, Setuju, Random Aman/Acak Total).
- Popup presensi, tombol **Salin Topik** forum, dan **Mentari Fox Playground**.
- **MentariFetchGuard** untuk mencegah badai HTTP 429 saat membuka shortcut.
- Transport AI **streaming SSE** (`stream: true`) dengan `createSseDecoder()`,
  potongan `CHUNK` delta-only lewat Port `mentari:ai-stream`, penggunaan hasil
  parsial saat timeout, dan fallback otomatis per endpoint
  (tanpa stream / `max_completion_tokens` / tanpa `reasoning_effort`).
- Dukungan multi-provider AI: Mentari Route (default), Google Gemini, Groq,
  OpenAI, OpenRouter, dan Custom (OpenAI-compatible).

### Diubah
- Seluruh antarmuka memakai tema **Deep Starry Galaxy Space Purple** yang
  konsisten dan kontras tinggi.
- Latar halaman login dikompresi dari PNG (1.28 MB) menjadi WebP (~81 KB).
- Timer polling `setInterval` di dashboard/login diganti
  `MutationObserver` + `requestAnimationFrame`.
- API key dipindah ke `chrome.storage.local` dan seluruh request AI dijalankan
  melalui Service Worker; content script tidak pernah menerima plaintext API key.
- Hook progres `onProgress({ chars, text })` dan `onStatus` diteruskan ke panel
  agar token pertama terlihat lebih cepat.

### Diperbaiki
- Berbagai perbaikan stabilitas pada rilis v3.0 (Chromium/Edge).
