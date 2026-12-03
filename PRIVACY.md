# Kebijakan Privasi — Tutur (Kamus Inggris–Indonesia)

Berlaku sejak: 2 Desember 2026 · Diperbarui: 3 Desember 2026 · Pengembang: Fikri (fikriansyah15@gmail.com)

**Ringkasnya:** Tutur tidak memerlukan akun dan tidak menampilkan iklan. Tutur tidak mengumpulkan, menjual, atau membagikan data pribadi Anda.

## Data yang tersimpan di perangkat Anda
- Favorit, riwayat pencarian, dan pengaturan disimpan **hanya di perangkat Anda**. Semuanya tidak pernah dikirim ke server pengembang.
- Anda bisa menghapus riwayat kapan saja (tab Riwayat → Hapus semua). Menghapus aplikasi juga menghapus semua data ini.

## Mikrofon (pencarian suara)
- Mikrofon hanya dipakai saat Anda menekan tombol mikrofon.
- Ucapan diubah menjadi teks oleh layanan pengenalan suara bawaan perangkat (misalnya Google). Tutur mengutamakan pengenalan offline.
- Tutur **tidak merekam dan tidak menyimpan** suara Anda.

## Koneksi internet
Tutur memakai internet hanya untuk:
1. **Memeriksa dan mengunduh pembaruan kamus** dari server pembaruan Tutur (GitHub Pages). Permintaan ini tidak memuat data pribadi. Seperti layanan web lain, server dapat mencatat alamat IP secara teknis.
2. **Paket terjemahan offline** (Google ML Kit), diunduh sekali saat Anda mengaktifkannya. Terjemahan berjalan di perangkat, dan teks Anda tidak dikirim ke Google untuk diterjemahkan. Sesuai ketentuan Google, komponen ML Kit mengirim **metrik diagnostik** ke Google (jenis dan versi perangkat, versi Android, nama dan versi aplikasi, kinerja seperti lama proses, ukuran masukan/keluaran, dan bahasa yang dipakai). Data ini dienkripsi saat dikirim, tidak memuat teks Anda, dan dipakai Google untuk memelihara layanan ML Kit. Jika tidak menghendakinya, jangan aktifkan paket terjemahan offline; kamus tetap bisa dipakai penuh.
3. **Kamus lain** (Cambridge, Merriam-Webster, Oxford, Longman, OED, KBBI). Semuanya **hanya saat Anda membukanya**. Halaman itu dimuat langsung dari situs penerbitnya dan tunduk pada kebijakan privasi masing-masing penerbit.
4. **Terjemah Gaya (AI)**, hanya saat Anda menekan *Terjemahkan* dan sudah menyetujui pemberitahuan. Teks yang Anda tulis dikirim melalui server Tutur (Cloudflare) ke salah satu layanan model AI berikut, dicoba berurutan sampai ada yang tersedia: Groq, Cerebras, Z.ai (Zhipu, GLM), Google Gemini, Meituan LongCat, Novita AI, NVIDIA, Ollama Cloud, OpenRouter, Requesty, Cloudflare Workers AI, Mistral, DeepSeek, dan Moonshot (Kimi). Setiap layanan memproses teks sesuai kebijakan privasinya sendiri; sebagian layanan gratis dapat memakai teks untuk meningkatkan layanannya. Server Tutur tidak menyimpan teks Anda di database; agar kalimat yang sama bisa dijawab lebih cepat, hasil terjemahan disimpan sementara di cache Cloudflare paling lama 7 hari, dengan kunci berupa sidik acak (hash) dan tanpa kaitan dengan pengguna mana pun. Pembatasan pemakaian dilakukan berdasarkan alamat IP sementara. Laporan hasil AI yang Anda kirim lewat tombol *Laporkan* disimpan untuk perbaikan. **Jangan memasukkan data pribadi ke fitur ini.** Tanpa internet atau saat kuota habis, Tutur memakai terjemahan offline di perangkat (tanpa pilihan gaya).
5. **Kunci API sendiri (opsional)**. Jika Anda memasukkan kunci API Gemini atau OpenAI milik Anda, kunci disimpan terenkripsi hanya di perangkat Anda (Android Keystore) dan teks dikirim **langsung** dari perangkat ke Google atau OpenAI, tidak melalui server Tutur. Pemakaian dan biayanya mengikuti akun Anda di layanan tersebut. Anda dapat menghapus kunci kapan saja di Pengaturan.
6. **Suara kualitas tinggi** (opsional). Fitur ini memakai suara online dari mesin Text-to-Speech perangkat.

## Tanpa pelacakan
Tutur tidak memuat SDK iklan, analitik, atau pelacak, dan tidak berjalan di latar belakang saat tidak dipakai. Pemeriksaan pembaruan kamus hanya dilakukan saat aplikasi dibuka (paling sering sekali per 6 jam) dan ditunda saat mode hemat baterai aktif atau HP sedang panas.

## Anak-anak
Tutur adalah aplikasi pendidikan untuk umum. Tutur tidak mengumpulkan data pribadi dari siapa pun, termasuk anak-anak.

## Perubahan dan kontak
Perubahan kebijakan ini akan diumumkan di halaman ini. Pertanyaan bisa dikirim ke fikriansyah15@gmail.com.

---

# Privacy Policy — Tutur (English–Indonesian Dictionary)

Tutur has no accounts and no ads. It does not collect, sell or share personal data.

- **Favorites, history and settings** stay on your device only.
- **Microphone** is used only while you press the voice-search button. Speech is converted to text by your device's speech service. Tutur prefers on-device recognition and never records or stores audio.
- **Internet** is used only to:
  - download signed dictionary updates;
  - download the on-device translation pack (Google ML Kit), once, when you enable it. Translation runs on the device and your text is not sent to Google. Under Google's terms, ML Kit sends **diagnostic metrics** to Google (device model and OS version, app name and version, performance such as latency, input/output size and the languages used), encrypted in transit and without your text. If you do not want this, leave the offline translation pack off; the dictionary still works fully;
  - open external dictionaries (Cambridge, Merriam-Webster, Oxford, Longman, OED, KBBI) when you choose to. These pages are subject to their publishers' policies;
  - **Style translation (AI)**: only when you tap *Translate* after accepting the notice. Your text is sent through the Tutur server to one of these AI services, tried in turn until one is available: Groq, Cerebras, Z.ai (Zhipu, GLM), Google Gemini, Meituan LongCat, Novita AI, NVIDIA, Ollama Cloud, OpenRouter, Requesty, Cloudflare Workers AI, Mistral, DeepSeek and Moonshot (Kimi). Each processes the text under its own privacy policy; some free tiers may use it to improve their services. The Tutur server does not store your text in a database; to answer repeated text faster, results are kept in Cloudflare's cache for up to 7 days under a random hash, not linked to any user. Do not enter personal data. Offline or when the quota is used up, Tutur uses its on-device translation (no styles).
  - **Your own API key (optional)**: a Gemini or OpenAI key you enter is stored encrypted on your device only (Android Keystore); text is sent directly from your device to Google or OpenAI, not through the Tutur server. Usage and cost follow your own account. You can delete the key in Settings.
- **Contact:** fikriansyah15@gmail.com
