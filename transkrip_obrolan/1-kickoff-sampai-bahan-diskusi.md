# Obrolan 1: kick-off, pemilihan case, dan bahan diskusi

Berisi pesan Renaldy, jawaban Claude, dan daftar langkahnya. Keluaran mentah alat tidak disertakan. Waktu dalam WIB.


## 14-12-2026


### Renaldy, 15.07

saya sekarang sedang menonton live yt saya mau yang menonton dan merekap data penting penting dari sana apakagh bisa jika bisa cari skill nya


### Claude, 15.07

- _Langkah: Check claude-mem health and available video tools_
- _Langkah: Search the skills catalog for YouTube live recap skills_
- _Langkah: Check claude-mem health and available video tools_
- _Langkah: Show top catalog matches and repository stars_
- _Langkah: Check stars and locate skill files for the top candidates_
- _Langkah: Check the YouTube channel status and live options_
- _Langkah: Read candidate skill files for live stream support and requirements_
- _Langkah: Read the install steps and live-watch example_

Bisa, tapi rekapnya per potongan (misalnya tiap 5-10 menit), jadi tertinggal beberapa menit dari live.

**Rekomendasi: pasang `watching-videos` dari [oxbshw/watch-skill](https://github.com/oxbshw/watch-skill)** (1.3K install, 671 bintang, update terakhir 9 Desember 2026).
- Dari kandidat yang saya periksa, hanya ini yang dokumentasinya jelas mendukung live.
- Bisa mengambil gambar layar, teks di layar (slide, angka), dan ucapan.
- Transkripsi berjalan di komputer Anda, tanpa API key.

| Alternatif | Install | Bintang repo | Kekurangan |
|---|---|---|---|
| `jimliu/baoyu-skills@baoyu-youtube-transcript` | 24.4K | 28.408 | Hanya ambil subtitle, tidak melihat gambar; dokumentasinya tidak menyebut live |
| `coreyhaines31/makerskills@watch-video` | 1.8K | 988 | Untuk video biasa; dokumentasinya tidak menyebut live |

**Tanpa memasang apa pun**, saya bisa coba ambil subtitle lewat `agent-reach` dan `yt-dlp` yang sudah ada. Cara ini paling aman setelah live selesai. Saat masih live, subtitle sering belum tersedia.

**Yang akan dipasang:**

```powershell
npx skills add oxbshw/watch-skill@watching-videos -g
```

```powershell
pip install "watch-skill[standard,ocr,whisper]"
```

```powershell
watch-skill doctor
```

Perintah terakhir juga memasang `ffmpeg`, yang belum ada di komputer Anda. Model transkripsi diunduh sekali saat pertama dipakai. GPU RTX 3060 6 GB Anda mungkin bisa mempercepatnya, tapi ini belum saya cek.

claude-mem aktif di port 37754, tetapi login Claude Code-nya kedaluwarsa, jadi catatan mungkin tidak tersimpan. Jalankan `claude auth login` di terminal untuk memperbaruinya.

Belum dicek: skill ini belum saya uji pada live YouTube, dan kodenya belum saya audit. Live privat atau khusus member kemungkinan tidak bisa diambil.

Skill: cara-berpikir-claude, using-superpowers, karpathy-guidelines, prompt-audit, find-skills, agent-reach

Boleh saya pasang skill `watching-videos`, paket `watch-skill`, dan `ffmpeg`? Kalau ya, kirim juga link live-nya.


### Renaldy, 15.11

Ya, pasang


### Claude, 15.11

- _Langkah: Install the watching-videos skill globally_
- _Langkah: Install the watch-skill Python package with OCR and Whisper_

Pemindai keamanan memberi peringatan untuk skill ini (Socket: CRITICAL, Snyk: MEDIUM). Saya periksa dulu sebelum menjalankannya, sambil mengecek live-nya dengan `yt-dlp`.

- _Langkah: Read the security scanner reports for the skill_
- _Langkah: Read the live stream's metadata and caption availability_
- _Langkah: List the live stream's captions and formats_
- _Langkah: Check the package install progress_
- _Langkah: Sample the live captions and check the install progress_
- _Langkah: Download all live caption segments so far_
- _Langkah: Download the live audio from the start for 90 seconds_

Audio terambil lancar dari detik pertama. Perekaman saya teruskan di latar belakang sampai live selesai (maksimal 3 jam).

- _Langkah: Keep recording the live audio until the stream ends_
- _Langkah: Wait for the package install to finish_
- _Langkah: Check OpenCV health and run the watch-skill doctor_
- _Langkah: Check install changes, doctor progress and recording status_

Yang perlu dicatat: pemasangan menimpa OpenCV Anda dengan versi tanpa GUI (`cv2.imshow` mati). Saya pulihkan setelah `doctor` selesai. Sementara itu, transkripsi saya mulai.

- _Langkah: Transcribe the recorded audio locally, trying the GPU first_
- _Langkah: Run the local transcription on the GPU_

GPU butuh pustaka CUDA yang belum ada, dan itu di luar yang Anda setujui. Saya pakai CPU.

- _Langkah: Run the local transcription on the CPU_

### Renaldy, 15.29

simpan

[1 gambar dilampirkan]


### Claude, 15.29

- _Langkah: Copy the slide image into the project folder_
- _Langkah: Read recording, transcription and doctor status_
- _Langkah: Save the second slide and read the partial transcript_
- _Langkah: Check whether recording and transcription are still running_

Kedua slide tersimpan di [rekap.md](rekap.md). Slide 1 lengkap dengan [gambarnya](01-customer-engagement-loop.webp). Slide 2 hanya isi teksnya, karena file gambarnya tidak ada di folder gambar sesi.

Rekap ucapan baru sampai **menit 19:27**, karena transkripsi ikut berhenti saat Anda menyela. Sejauh ini:
- **Peserta:** 422 tim, pendaftaran sudah ditutup.
- **Seleksi:** 422 → 24 → 12 → 6 tim.
- **Fase 1 (sekarang):** mentorship, pilih use case, lalu kirim proposal.
- **Fase 2:** perbaiki proposal, kirim video, dan live Q&A untuk 12 terbaik.
- **Fase 3:** 6 tim membuat prototipe di Jakarta dan BSD.
- **Fokus:** Meta Business Agent dan WhatsApp Business.
- **Hadiah:** total 4.799 USD. Angka ini dari transkripsi otomatis, jadi cocokkan dengan guidebook.

Tenggat proposal, kriteria penilaian, dan daftar business case belum ada di bagian yang sudah ditranskripsi.

**Status:**
- Audio live masih direkam di latar belakang, jadi bagian setelah 19:27 tidak hilang selama komputer tetap menyala.
- **OpenCV Anda berubah:** pemasangan tadi menimpa versi 4.13 dengan 5.1 tanpa GUI. Proyek yang memakai `cv2.imshow` akan error sampai saya pulihkan.
- `ffmpeg` masih diunduh, jadi saya belum bisa mengambil slide langsung dari video. Kirim saja screenshot slide yang penting.

Skill: watching-videos, find-skills, cara-berpikir-claude, karpathy-guidelines, using-superpowers, prompt-audit

Boleh saya lanjutkan transkripsi dari rekaman audio dan pulihkan OpenCV ke versi 4.13?


### Renaldy, 15.31

Ya, lanjutkan


### Claude, 15.31

- _Langkah: Resume the transcription from minute 19:31_
- _Langkah: Check doctor and recording status_

Dua slide baru saya simpan, dan transkripsi lanjut dari 32:11.

- _Langkah: List the new images and restore OpenCV 4.13 with GUI_
- _Langkah: Transcribe the newly recorded audio_

OpenCV sudah pulih ke 4.13 dengan GUI. Gambar yang dikirim saat saya bekerja tidak tersimpan sebagai file, jadi saya ambil slide aslinya langsung dari video live (720p).

- _Langkah: Extract changed slides from the live video_
- _Langkah: Read the new transcript lines and extracted slides_
- _Langkah: Update the recap with deadlines and the saved use case slides_
- _Langkah: Save the SIMinvest slide and read the latest transcript_
- _Langkah: Transcribe the next batch of recorded audio_
- _Langkah: Combine key slides into contact sheets_

Gambar slide asli berhasil diambil dari video, termasuk jadwal resmi dan slide use case. Saya baca QR formulirnya, lalu perbarui rekap dengan data dari slide.

- _Langkah: Decode the form QR code and fetch newer slides_
- _Langkah: Build a contact sheet and read new transcript lines_
- _Langkah: Add official dates and slide images to the recap, then verify links_
- _Langkah: Save the solution scope slide and fetch newer frames_
- _Langkah: Combine the two newest slides and read the transcript_
- _Langkah: Process the next ten minutes of the live stream_
- _Langkah: Read the doctor result and recheck OpenCV_

Saya masukkan slide terakhir dan catatan ucapan terbaru ke rekap, lalu melapor.

- _Langkah: Add the scope slide and latest spoken notes to the recap_
- _Langkah: Save the WhatsApp Business Solutions slide text_
- _Langkah: Save the Meta Business Agent slide text_

Semua slide yang Anda kirim sudah tersimpan isinya di [rekap.md](rekap.md), dan rekap ucapan sudah sampai menit 41:43. Gambar slide ada di folder `slide`, kecuali dua slide terakhir (WhatsApp Business Solutions dan Meta Business Agent) yang baru berupa teks.

**Tenggat dari slide resmi:**

| Waktu | Yang harus dilakukan |
|---|---|
| 15 Des, 16.00 WIB | Business mentorship |
| 16 Des, 16.00 WIB | Tech mentorship oleh Meta |
| **16 Des, 23.59 WIB** | **Pilih use case** di https://forms.gle/wFw15pC19x1tesGEA |
| 17 Des, 12.00 WIB | Pengumuman use case tim |
| **31 Des, 23.59 WIB** | **Kirim proposal** (PDF, maksimal 10 MB) di https://event.1engage.ai/martechhack2026 |
| 10 Jan 2027 | Pengumuman Top 24 |

**Yang perlu diperhatikan:**
- **Memilih 1 use case saja berarti langsung mendapat use case itu.** Kalau memilih 2, panitia yang menentukan. Kalau tidak memilih, use case diberikan secara acak.
- Pilihannya: ESTABIZ, MyRepublic, GWS Wellness, Sinar Mas Sekuritas, Sinar Mas Multifinance, dan SIMinvest.
- Proposal belum perlu produk jadi. Aplikasi dan data dummy boleh dipakai.
- Kolom Product di slide SIMinvest sama dengan slide Multifinance, kemungkinan salah tempel. Sebaiknya tanyakan ke panitia.

Format proposal dan kriteria penilaian belum masuk rekap. Live masih direkam, dan potongan sekitar 10 menit berikutnya akan diproses otomatis. Biarkan komputer dan aplikasi ini tetap menyala.

OpenCV sudah kembali ke 4.13 dan `cv2.imshow` didukung lagi. `pip check` akan mengeluhkan `rapidocr` butuh `opencv-python-headless`; abaikan saja, karena memasangnya akan merusak OpenCV lagi. `ffmpeg` juga sudah terpasang.

Ucapan ditranskripsi otomatis, jadi bisa ada salah dengar. Tabel tenggat di atas saya ambil dari slide.

Skill: watching-videos, find-skills, cara-berpikir-claude, karpathy-guidelines, using-superpowers, prompt-audit


### Renaldy, 15.43

simpan

[2 gambar dilampirkan]


### Claude, 15.44

- _Langkah: Save both slide images and add their content to the recap_

Kedua slide tersimpan di [rekap.md](rekap.md), lengkap dengan gambarnya:

- **[Developer Hub](slide/12-developer-hub.png):** tautan dokumentasi, daftar sumber belajar, dan dukungan untuk WhatsApp Business Platform.
- **[AI-enabled funnel management](slide/13-ai-enabled-funnel-management.webp):** empat kemampuan Meta Business Agent, yaitu discovery, capture leads, mengurangi drop-off, dan menaikkan konversi. Slide ini cocok untuk use case ESTABIZ dan SIMinvest, karena keduanya soal pelanggan yang berhenti di tengah jalan.

Nomor gambar 10 dan 11 saya sisakan untuk dua slide WhatsApp sebelumnya yang gambarnya belum ada. Keduanya akan saya ambil dari video saat potongan live berikutnya selesai diproses. Rekap ucapan masih sampai menit 41:43.

Skill: watching-videos


### Renaldy, 15.44

simpan

[1 gambar dilampirkan]


### Claude, 15.44

- _Langkah: Save the slide image and add its content to the recap_

Slide tersimpan di [rekap.md](rekap.md), [gambarnya](slide/14-context-aware-interactions.webp) juga.

Isinya tiga kemampuan Meta Business Agent: mengingat pelanggan antar sesi, follow-up proaktif, dan layanan setelah pembelian. Ini paling relevan untuk Sinar Mas Multifinance (pengingat bayar) dan GWS Wellness (perawatan setelah pemakaian).

Skill: watching-videos


### Renaldy, 15.44

sudah selesai semuanya ?


### Claude, 15.44

- _Langkah: Check recording, transcription and live status_

Belum, dua-duanya masih berjalan karena live-nya belum selesai (dicek 15:44).

| Bagian | Status |
|---|---|
| Slide yang Anda kirim | Semua isinya tersimpan. Gambar dua slide WhatsApp (Business Platform dan AI Agent) belum ada |
| Rekaman | Masih berjalan, sudah sekitar 45 menit dari awal live |
| Rekap ucapan | Baru sampai menit 41:43. Potongan berikutnya diproses otomatis sekitar 15:53 |
| Format proposal dan kriteria penilaian | Belum masuk rekap |

**Tentang rekamannya:**
- Yang direkam **hanya audio**, bukan video. Panitia bilang link rekaman videonya akan dibagikan.
- Audionya masih berupa potongan kecil di folder sementara, belum di folder proyek. Setelah live selesai, saya gabungkan jadi satu file dan pindahkan ke `rekap_live`.
- Perekaman berhenti sendiri saat live selesai, atau paling lama sekitar pukul 18:15.

Jangan matikan komputer atau tutup aplikasi ini sampai saya kabari selesai.

Skill: watching-videos


### Renaldy, 15.45

simpan

[2 gambar dilampirkan]


### Claude, 15.45

- _Langkah: Save both case study slides and their content_

Kedua studi kasus tersimpan di [rekap.md](rekap.md), lengkap dengan gambarnya:

- **[Trendyol](slide/15-studi-kasus-trendyol.webp) (e-commerce):** cross-sell otomatis setelah pesanan dikonfirmasi, lalu checkout satu ketukan. Polanya cocok untuk ESTABIZ dan GWS Wellness.
- **[Movida](slide/16-studi-kasus-movida.webp) (rental mobil):** verifikasi wajah, formulir, dan pembayaran tanpa keluar dari chat. Polanya cocok untuk **Sinar Mas Sekuritas dan SIMinvest**, karena pembicara menyebut KYC dengan foto KTP dan wajah bisa dilakukan lewat WhatsApp.

Skill: watching-videos


### Renaldy, 15.45



[1 gambar dilampirkan]


### Claude, 15.45

- _Langkah: Save the Deliveroo case study slide and its content_

Studi kasus Deliveroo tersimpan di [rekap.md](rekap.md), [gambarnya](slide/17-studi-kasus-deliveroo.webp) juga.

Poin utamanya: menjangkau lagi pelanggan yang sudah menghapus aplikasi, lebih dari 20 integrasi API, dan pemesanan lewat percakapan yang berakhir di checkout aplikasi. Polanya paling dekat dengan **SIMinvest**: mengajak kembali pengguna yang berhenti lewat WhatsApp, lalu mengarahkan mereka ke transaksi di aplikasi.

Skill: watching-videos


### Renaldy, 15.46

yg di yt kamu sudahs elsai rekam?


### Claude, 15.46

- _Langkah: Check whether the live stream and recording are still running_

Belum selesai. Live-nya masih jalan, dan rekamannya masih mengikuti. Saat dicek pukul 15:46, potongan terbaru baru saja masuk, jadi sudah sekitar 47 menit terekam dari awal live.

Anda tidak perlu melakukan apa pun. Perekaman berhenti sendiri saat live selesai (paling lama sekitar 18:15). Setelah itu saya gabungkan audionya jadi satu file di `rekap_live`, lalu lengkapi rekap sampai akhir.

Yang direkam hanya audio. Kalau ada slide penting, tetap kirim screenshot-nya seperti tadi.

Skill: watching-videos


### Renaldy, 15.47

rekaman yg direkam itu audio dalem kan jadi meskipun hujan tidak terekam?


### Claude, 15.47

Betul, hujan di tempat Anda tidak terekam. Audionya diunduh langsung dari server YouTube, bukan lewat mikrofon atau speaker laptop. Suara di ruangan Anda tidak masuk, dan volume laptop atau video yang di-pause juga tidak berpengaruh.

Yang bisa mengganggu hanya koneksi internet. Kalau putus sebentar, perekaman mencoba lagi dan mengambil bagian yang terlewat. Kalau putus lebih lama, perekaman bisa berhenti dan perlu saya jalankan lagi. Bagian yang terlewat masih bisa diambil selama YouTube menyediakan siarannya dari awal, seperti sekarang.

Suara bising dari sisi pembicara tetap ikut terekam, karena itu bagian dari siarannya.

Skill: watching-videos


### Renaldy, 15.47

sekrang sudah berapa menit rekamannya ?


### Claude, 15.47

- _Langkah: Calculate the recorded duration so far_

Sudah **sekitar 48 menit** (pukul 15:47), dihitung dari awal live. Rekaman masih berjalan normal dan mengikuti siaran.

Skill: watching-videos


### Renaldy, 15.47

simpan

[1 gambar dilampirkan]


### Claude, 15.48

- _Langkah: Save the business proposal format slide and its content_

Format proposal tersimpan di [rekap.md](rekap.md), [gambarnya](slide/18-format-business-proposal.webp) juga. Ini salah satu slide terpenting untuk fase 1.

**Aturan format:**
- A4 portrait, **8-10 halaman** di luar cover dan appendix
- Bahasa Indonesia atau Inggris
- Font minimal 10 pt, spasi 1,5
- PDF maksimal 10 MB, batas kirim **31 Des 2026, 23.59 WIB**

**Isi wajib:**
1. Executive Summary
2. Problem Statement & Market Opportunity (harus didukung data)
3. Strategic Solution
4. Target Persona & User Journey (termasuk eskalasi ke agen manusia)
5. Technical Feasibility & Architecture (termasuk pencegahan halusinasi AI)
6. Go-To-Market & Customer Journey
7. Business Impact (KPI)
8. Appendix

Mock up dan peta integrasi masuk appendix, jadi tidak memakan jatah halaman. Yang belum ada di rekap tinggal **kriteria penilaian**. Kalau slide-nya muncul, kirim saja.

Skill: watching-videos


### Renaldy, 15.53

jika token saya habsi itu autosave kan ?


### Claude, 15.53

Saya cek dulu apa yang sudah aman, dan saya buat penyimpanannya berjalan sendiri tanpa perlu saya.

- _Langkah: Create and test automatic saving of audio and transcript to the project_
- _Langkah: Automatically save audio and transcript every five minutes_

Sebagian besar ya. Barusan saya juga membuat audio dan transkrip tersimpan sendiri ke folder proyek, jadi bagian itu tidak memakai token.

| Data | Kalau token habis |
|---|---|
| [rekap.md](rekap_live/rekap.md) dan slide yang sudah disimpan | Aman, sudah ada di laptop |
| [Audio live](rekap_live/audio_live.m4a) | Sudah tersimpan 54 menit. Seharusnya terus diperbarui sampai live selesai |
| [Transkrip ucapan](rekap_live/transkrip_otomatis.txt) | Seharusnya terus diperbarui. Sekarang baru sampai sekitar menit 41 |
| Slide baru yang belum Anda kirim | **Tidak tersimpan.** Screenshot sendiri dan simpan di laptop |
| Rekap rapi dari ucapan setelah menit 41:43 | **Berhenti**, karena bagian ini butuh saya |

Audio dan transkrip diperbarui berkala, setelah tiap potongan selesai ditranskripsi. Syaratnya, **aplikasi ini tetap terbuka, laptop tidak sleep, dan internet tersambung**. Penyimpanan pertama ke folder proyek sudah saya uji, tetapi pembaruan otomatisnya baru saja dimulai dan belum terbukti berjalan.

Kalau token habis, tunggu kuotanya kembali lalu tulis "lanjutkan rekap dari transkrip" di sesi ini. Kalau audionya terputus, rekaman dari panitia bisa jadi cadangan.

Skill: watching-videos


### Renaldy, 15.56

jadi masih lanjut skrg recordnya ?


### Claude, 15.56

- _Langkah: Check recording and auto-save progress_

Ya, masih merekam: sudah sekitar 57 menit, dan live-nya masih jalan. Transkrip juga baru bertambah sampai menit 53, jadi sekalian saya lengkapi rekapnya.

- _Langkah: Fetch newer slides and read the new transcript_
- _Langkah: Build a contact sheet of the newer slides_

Ada temuan penting yang belum Anda kirim: Twibbon Campaign dengan tenggat 17 Desember. Saya masukkan sekalian.

- _Langkah: Add the Twibbon deadline, proposal guidance and new slides to the recap_

QR-nya tidak terbaca, jadi tautan Twibbon saya cek dari gambar yang diperbesar.

- _Langkah: Verify the Twibbon form link from the enlarged slide_
- _Langkah: Confirm both form links and check auto-save_

Ya, masih merekam dan live-nya belum selesai. Audio di folder proyek sudah sekitar 57 menit, dan simpan otomatisnya terbukti berjalan (pembaruan terakhir 15:57).

[rekap.md](rekap_live/rekap.md) sekarang lengkap sampai **menit 56:50**. Ada beberapa hal penting yang baru masuk:

**Tenggat baru: Twibbon Campaign, 17 Des 23.59 WIB**
- Klaim poin di https://forms.gle/CsqSXcGphhSjwptB8. Tautan ini dan formulir use case sudah saya cek, dan keduanya membuka form yang benar.
- Ikut Twibbon menambah nilai keaktifan di tahap pertama.

**Arahan AIBI untuk proposal:**
- Bentuknya **dokumen, bukan slide presentasi**.
- Nama file: `TeamCode_University_Brand Name.pdf`.
- Masalah harus punya **bukti validasi**, misalnya wawancara atau user research. Ini lebih dihargai juri.
- Sertakan diagram arsitektur, bukan narasi saja.
- Ubah dampak menjadi angka finansial sebisa mungkin.
- Tulis Executive Summary paling akhir.

Gambar dua slide WhatsApp yang tadi kurang juga sudah masuk. **Kriteria penilaian** belum ada di rekap sampai menit itu, dan kemungkinan dibahas setelahnya.

Skill: watching-videos


### Renaldy, 15.59

serkang sesi qna ya? jadi selesaikan dsini saja qna ga usah di record


### Claude, 15.59

- _Langkah: Check progress before stopping the recording_
- _Langkah: Confirm the recording processes have stopped_
- _Langkah: Transcribe the remaining audio and fetch the last slides_

Ya, sekitar 1 jam. Rekaman sudah berhenti di sekitar menit 61, dan titik potongnya saya ambil dari transkrip saat QnA dimulai.

- _Langkah: Wait for the final transcription and read it_

Kriteria penilaian ketemu di menit 57:18, dan QnA mulai di 59:12. Saya cocokkan bobotnya dengan slide.

- _Langkah: Collect the scoring slide frames_
- _Langkah: Trim audio and transcript before QnA, add scoring, and verify everything_

Selesai. Rekaman sudah dihentikan, dan semuanya dipotong di **59 menit 12 detik**, tepat sebelum QnA dibuka.

**Hasilnya di folder `rekap_live`:**
- [rekap.md](rekap.md): rekap lengkap dari awal sampai kriteria penilaian
- [audio_live.m4a](https://www.youtube.com/live/xGZhu6Qa-Jw): audio live
- [transkrip_otomatis.txt](transkrip_otomatis.txt): transkrip mentah, ada beberapa kata salah dengar
- `slide`: 28 gambar slide

**Kriteria penilaian proposal** (dari slide resmi, total 100%):

| Kriteria | Bobot |
|---|---|
| Solution & Value Proposition | **20%** |
| Problem & User Insight | 15% |
| Meta Technology Implementation | 15% |
| Business Model & Measurable Impact | 15% |
| Market Opportunity | 10% |
| Adoption Strategy | 10% |
| Feasibility & Implementation Plan | 10% |
| Team & Proposal Quality | 5% |

AIBI juga mengingatkan agar proposal **tidak disusun dengan AI**. AI boleh membantu, tetapi juri akan melihat mana yang original.

**Yang harus dikerjakan tim Anda:**
1. **16 Des, 23.59 WIB:** [pilih use case](https://forms.gle/wFw15pC19x1tesGEA). Isi dua pilihan beserta alasannya, atau satu saja kalau sudah yakin, karena pilihan tunggal langsung ditetapkan.
2. **17 Des, 23.59 WIB:** [klaim poin Twibbon](https://forms.gle/CsqSXcGphhSjwptB8).
3. **31 Des, 23.59 WIB:** [kirim proposal](https://event.1engage.ai/martechhack2026) dalam PDF.

Business mentorship berlangsung besok, 15 Des, pukul 16.00 WIB. Laptop sudah boleh dimatikan.

Skill: watching-videos


### Renaldy, 16.03

oke jadi selesai? sduah kamu simpan di sini semua , di folder ini ?


### Claude, 16.03

Ya, selesai. Semuanya ada di folder proyek ini, di dalam subfolder `rekap_live`:

`D:\File Perkuliahan,DLL,Arsip\Proyek\hackaton_martech\rekap_live`

| Isi | Keterangan |
|---|---|
| [rekap.md](rekap.md) | Rekap lengkap, mulai dari sini |
| [audio_live.m4a](https://www.youtube.com/live/xGZhu6Qa-Jw) | Audio 59 menit, tanpa QnA |
| [transkrip_otomatis.txt](transkrip_otomatis.txt) | Transkrip mentah |
| `slide` | 28 gambar slide |

Semua slide yang Anda kirim sudah masuk, dan semua tautan gambar di rekap sudah saya cek berfungsi. Tidak ada lagi proses rekaman yang berjalan.

Kalau folder ini dipindahkan, pindahkan `rekap_live` utuh supaya gambar di `rekap.md` tetap muncul.

Skill: tidak ada


## 15-12-2026


### Renaldy, 23.03

saya mau mengambil use case yang ini jadinya

[1 gambar dilampirkan]


### Claude, 23.03

- _Langkah: Read the top of the recap before editing_

Fakta untuk GateGuard:
1. Permintaan: user memutuskan mengambil use case MyRepublic.
2. Perintah ini hanya membaca bagian atas rekap.md, yang berubah di disk, sebelum saya mencatat keputusan di sana.

- _Langkah: Read the top of the recap before editing_

Keputusan Anda sudah saya catat di awal [rekap.md](rekap_live/rekap.md), dengan tautan ke bagian MyRepublic.

**Yang perlu Anda lakukan:** kirim [formulir pemilihan use case](https://forms.gle/wFw15pC19x1tesGEA) **paling lambat 16 Des, 23.59 WIB**. Formulir ini harus Anda kirim sendiri.

- **Pilih MyRepublic saja, satu opsi.** Sesuai aturan di slide, pilihan tunggal langsung menjadi use case tim. Kalau memilih dua, panitia yang menentukan.
- Tulis alasan memilihnya.
- Kalau berubah pikiran, kirim ulang sebelum batas waktu. Yang berlaku kiriman terakhir.

**Inti tantangan MyRepublic:** dukungan purnajual lewat WhatsApp. Agen AI mendiagnosis gangguan Wi-Fi, memberi info teknisi dan perawatan secara proaktif, lalu meneruskan ke live agent yang jumlahnya terbatas.

Skill: tidak ada

Mau saya bantu susun alasan pemilihan MyRepublic untuk diisi di formulir?


### Renaldy, 23.07

Ya, bantu susun


### Claude, 23.07

- _Langkah: Read the questions on the use case selection form without submitting_

Formulirnya berbahasa Inggris, jadi drafnya juga dalam bahasa Inggris. Isian yang wajib hanya tiga: **Team Code**, **Business Case 1** (pilih *MoraRepublic*), dan alasannya. Business Case 2 kosongkan saja, supaya MyRepublic langsung ditetapkan.

**Why do you choose Business Case 1?**

```text
We chose MoraRepublic because its challenge is very close to our daily lives: [contoh pengalaman tim, misalnya "several of us rely on home fiber for online classes and gaming, and have struggled to get clear answers when the connection drops"]. When Wi-Fi drops or latency spikes, subscribers contact multiple channels, wait in queues and repeat the same basic troubleshooting, while maintenance or technician delays are rarely communicated. For gamers, remote workers and families who expect near-zero downtime, this silence leads to repeated follow-ups and churn to rival ISPs.

We see a strong fit for Meta Business Agent on WhatsApp. The agent can guide first-level diagnosis, collect the customer's location, plan and symptoms, and send proactive updates on maintenance and technician arrival. When a human is needed, it hands over a complete case to a live agent, so a small support team can resolve more issues without customers repeating themselves.

Our team combines [jurusan anggota, misalnya "informatics, management and communication"] backgrounds, which lets us cover the technical integration as well as the customer journey and adoption strategy. We also believe the same approach can be applied to other ISPs and subscription-based services.
```

Sebelum dikirim:
1. **Ganti dua bagian dalam kurung siku** dengan pengalaman dan jurusan tim Anda yang sebenarnya. Pengalaman nyata yang paling membedakan jawaban Anda, karena juri menilai keaslian.
2. Kalimat terakhir sengaja menyinggung peluang pasar di luar MyRepublic, karena itu salah satu kriteria penilaian (10%).
3. Team Code tidak saya ketahui. Isi dengan kode dari panitia.

Skill: tidak ada


### Renaldy, 23.08

gunakan semua skill , kan saya sudah memasang 3 skill wajib yg harus digunakan


### Claude, 23.08

Anda benar. Di dua jawaban terakhir saya tidak memanggil skill wajib dan menulis "Skill: tidak ada". Saya cek catatan aturannya dulu, lalu memuat semua skill wajib dan mengerjakan ulang draf alasannya.

Skill wajib sudah dimuat. Sekarang saya rapikan draf alasan memakai `clean-user-facing-text`.

- _Langkah: Score the draft text, run the Unicode clean pass, and check the watermark service_
- _Langkah: Show the stylometry score and density tier for the draft_

Anda benar, di dua jawaban sebelumnya saya tidak memanggil skill wajib. Sekarang semuanya sudah saya panggil, dan draf alasan formulir sudah saya periksa ulang.

Drafnya tersimpan di [alasan_formulir.txt](rekap_live/alasan_formulir.txt), isinya sama dengan draf sebelumnya, tinggal disalin ke formulir.

**Hasil pemeriksaan draf:**
- **clean-user-facing-text:** tidak ada karakter tersembunyi yang perlu dihapus. Skor gaya tulisan 0,12, masuk tingkat rendah. Karena itu teksnya tidak saya tulis ulang. Skor ini hanya ukuran kasar, bukan jaminan lolos detektor apa pun.
- **remove-ai-marks:** tidak bisa dijalankan, karena layanannya di `127.0.0.1:8765` tidak berjalan di komputer Anda. Untuk teks polos, skill ini hanya mengulang pemeriksaan karakter tersembunyi tadi, jadi hasilnya tidak berubah.
- **karpathy-guidelines:** hanya ada perubahan kecil pada kalimat yang perlu. Isi dan klaimnya tetap.
- **prompt-audit:** tidak berlaku di sini, karena tugas ini tidak menyentuh prompt atau file konfigurasi agen.

Draf ini belum bisa dikirim apa adanya. Dua bagian dalam kurung siku harus Anda ganti dengan pengalaman dan jurusan tim Anda yang sebenarnya. Bagian itulah yang membuat jawaban terasa asli, dan AIBI sudah mengingatkan juri bisa melihat mana yang original.

Koreksi ini juga sudah saya simpan di claude-mem, supaya skill wajib dipanggil di setiap tugas berikutnya.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit, clean-user-facing-text, remove-ai-marks


### Renaldy, 23.09

perlu root cause ga untuk ngebantu menggambarkan maslah ini atau flowchart atau blok diagram?


### Claude, 23.09

- _Langkah: Read the proposal format section of the recap_

Untuk formulir pemilihan use case (16 Des), tidak perlu. Isiannya hanya teks, jadi diagram tidak bisa dimasukkan.

Untuk proposal (31 Des), ketiganya perlu, masing-masing di bagian yang berbeda:

| Alat | Masuk ke bagian proposal | Gunanya |
|---|---|---|
| **Root cause** (5 Whys atau fishbone) | 2. Problem Statement | Menunjukkan mengapa pelanggan pindah ke ISP lain, bukan hanya gejalanya. Contoh: dukungan tersebar di banyak kanal, tidak ada kabar soal perawatan, live agent terbatas. |
| **Flowchart user journey**, kondisi sekarang dan sesudah | 4. User Journey | Sesuai arahan AIBI: tiap tahap, siapa yang menangani (AI, pegawai, atau teknisi di lapangan), dan masalah di tiap tahap, termasuk eskalasi ke live agent. |
| **Diagram blok arsitektur** | 5. Technical Feasibility | Diminta langsung oleh AIBI. Isinya WhatsApp, Meta Business Agent, CRM, sistem tiket gangguan, jadwal teknisi, dan knowledge base. Tandai mana bagian dari Meta dan mana yang dibuat tim. |

Root cause harus berangkat dari bukti, bukan dugaan. Wawancara dengan pelanggan ISP, sebaiknya juga pegawai CS, lalu cantumkan siapa respondennya, karena juri lebih menghargai masalah yang sudah divalidasi. Kriteria Problem & User Insight bernilai 15%, dan proposalnya dibatasi 8-10 halaman. Jadi taruh diagram yang besar di appendix dan tampilkan versi ringkasnya di badan proposal.

Ketiga diagram belum saya buat. Isinya bergantung pada hasil wawancara dan rancangan solusi tim.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit

Mau saya buatkan draf diagram arsitektur dan flowchart user journey MyRepublic sebagai titik awal?


### Renaldy, 23.09

Ya, buatkan


### Claude, 23.10

- _Langkah: Look for the draw.io desktop app and Node.js_

Draw.io desktop tidak terpasang, jadi diagram saya tulis langsung sebagai XML.

Hasil akhirnya PDF. Draw.io tidak terpasang, jadi saya cek dulu alat apa yang ada untuk membuat PDF.

- _Langkah: Check for a browser, Graphviz, and Python PDF libraries_
- _Langkah: Print the diagram page to PDF with headless Edge and render previews_

Ada satu cacat: judul tebal dan isi kotak tampil bersebelahan, padahal seharusnya bertumpuk. Saya perbaiki lalu cetak ulang PDF-nya.

- _Langkah: Fix the stacked labels, reprint the PDF, and render page 1 again_

PDF-nya sudah jadi: [diagram-myrepublic.pdf](diagram-myrepublic.pdf). Ketiga halaman sudah saya render dan periksa, tidak ada teks yang terpotong atau bertumpuk.

1. **Arsitektur** untuk bagian Technical Feasibility. Komponen dibagi tiga warna: yang disediakan Meta, yang dibuat tim, dan sistem MyRepublic.
2. **User journey saat ini.** Dua pain point dari slide ditandai merah: fragmented support dan silent maintenance.
3. **User journey usulan.** Isinya diagnosis oleh AI, notifikasi proaktif, tiket, jadwal teknisi, kabar real-time, dan konfirmasi selesai, plus jalur eskalasi ke live agent CS. Warna menunjukkan siapa yang menangani tiap tahap, sesuai arahan AIBI.

**Yang perlu Anda tahu sebelum dipakai di proposal:**
- **Ini masih draf dari asumsi.** Nama sistem di kolom oranye (CRM, monitoring jaringan, tiket, penjadwalan teknisi) hanya dugaan fungsi, bukan sistem yang benar-benar dipakai MyRepublic. Tanyakan saat mentorship.
- **Belum dicek ke dokumentasi Meta:** cara Meta Business Agent memanggil sistem luar, dan aturan pesan template WhatsApp untuk notifikasi proaktif.
- **Journey saat ini belum divalidasi wawancara.** Sesudah ada data wawancara, perbarui halaman 2.
- **Kalau mau mengubah diagram,** edit [diagram-myrepublic.html](diagram-myrepublic.html), lalu cetak ulang ke PDF. Draw.io tidak terpasang, jadi tidak ada file `.drawio` yang bisa diedit langsung.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit, drawio


### Renaldy, 23.14

udh isi pdf itu saja ga ada alasannya pemilihan?

dan analisa apakah tidka overkill dengan 3 tabel begitu?


### Claude, 23.14

PDF itu memang hanya berisi tiga diagram. Alasan pemilihan MyRepublic belum masuk ke sana. Alasannya ada di file terpisah, [alasan_formulir.txt](../alasan_formulir.txt), dan ditulis untuk formulir pemilihan, bukan untuk proposal.

**Apakah tiga diagram berlebihan?** Sebagian iya. Patokannya aturan proposal: 8-10 halaman A4, cover dan appendix tidak dihitung.

| Diagram | Diminta format proposal? | Saran |
|---|---|---|
| Arsitektur | Ya. AIBI meminta diagram arsitektur di bagian Technical Feasibility | Pertahankan, cukup setengah halaman |
| Journey usulan | Ya, bagian 4 User Journey Blueprint | Pertahankan, paling banyak satu halaman |
| Journey saat ini | Tidak diminta | Paling mudah dibuang. Pindahkan ke appendix, atau gabungkan ke journey usulan dengan menandai titik masalah di sana |

Kalau ketiganya dipasang satu halaman penuh, diagram memakan 3 dari 8-10 halaman, sekitar 30-37%. Itu terlalu berat untuk dokumen yang menurut AIBI harus analitis dan deskriptif, bukan slide. Masalah di kondisi sekarang lebih kuat kalau dijelaskan dengan teks dan data wawancara, karena kriteria Problem & User Insight menilai validasi, bukan gambar.

Ada satu risiko lagi. Di ukuran halaman penuh, teks di diagram kira-kira 7-8 pt, di bawah batas minimal 10 pt. Ini perkiraan saya dari skala gambar, belum diukur di PDF, dan belum jelas apakah batas itu juga berlaku untuk teks di dalam diagram. Kalau ragu, perbesar teksnya atau kurangi isi kotaknya.

Rekomendasi: dua diagram di badan proposal, yaitu arsitektur dan journey usulan, lalu journey saat ini dipindah ke appendix.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit

Mau saya ubah PDF-nya: journey saat ini dipindah ke appendix, ditambah satu halaman alasan pemilihan MyRepublic?


### Renaldy, 23.17

Ya, ubah PDF


### Claude, 23.17

Sekarang saya pindahkan journey saat ini ke akhir sebagai lampiran, lalu tambahkan gaya untuk halaman alasan.

- _Langkah: Move the current journey to an appendix, reprint the PDF, and list page titles_

PDF-nya sudah diperbarui, sekarang 4 halaman: [diagram-myrepublic.pdf](diagram-myrepublic.pdf).

1. **Alasan pemilihan MyRepublic:** masalahnya dekat dengan tim, pain point-nya berdampak ke bisnis, cocok dengan Meta Business Agent, bisa dipakai di luar MyRepublic, dan tim mampu mengerjakannya.
2. **Arsitektur.**
3. **Journey usulan.**
4. **Lampiran:** journey saat ini.

Judul tiap halaman dan ukuran halamannya sudah saya cek. Halaman alasan juga sudah saya render dan lihat. Halaman 2 sampai 4 isinya sama dengan versi sebelumnya yang sudah dicek, hanya urutannya yang berubah.

Masih ada dua bagian dalam kurung siku di halaman 1, yaitu pengalaman tim dan jurusan anggota. Isi dengan data tim yang sebenarnya sebelum dipakai. Risiko teks diagram yang lebih kecil dari 10 pt juga belum saya ubah.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit


## 16-12-2026


### Renaldy, 01.05

coba bikinkan saya punya footfloor kan untuk menejealskan sistematika desian untuk app nya buatkan juga untuk disini


### Claude, 01.05

"footfloor" saya baca sebagai skill **floorplan** milik Anda, yang dulu dipakai untuk blueprint LaFriend. Saya muat skill wajib dan floorplan dulu.

Kodenya belum ada, jadi saya buat **blueprint** (jalur rencana). Saya baca dulu panduannya.

- _Langkah: Read the floorplan blueprint and schema guides_
- _Langkah: Write the PRD summary and the floorplan plan file_
- _Langkah: Write the architecture file, then run the floorplan plan and build checks_

Langkah flow hanya boleh menunjuk ke bagian atau file, bukan ke endpoint. Saya arahkan langkah-langkah itu ke file yang menanganinya.

- _Langkah: Point flow steps at files and rebuild the floorplan_

Build bersih. Sekarang saya buka di browser pane untuk dicek.

- _Langkah: Start the floorplan map server without opening a browser_

Peta gagal dilayout. ELK menolak salah satu sambungan. Saya baca pesan lengkapnya.

- _Langkah: Remove the service-to-service edge and rebuild_

Layout sudah berhasil. Saya cek isi papannya dengan "fit to screen".

Blueprint floorplan untuk sistem MyRepublic sudah jadi dan terbuka di browser pane: http://127.0.0.1:4378

Karena aplikasinya belum dibangun, ini peta rencana yang disusun dari use case, bukan hasil scan kode.

**Bentuk sistemnya:**
- **Dari Meta:** Meta Business Agent dan WhatsApp Business Platform.
- **Server integrasi (dibuat tim):** penghubung antara agen AI dan sistem MyRepublic. Isinya layanan untuk agen AI (kenali pelanggan, cek gangguan di area, diagnosis, tiket, jadwal teknisi, serah terima ke CS, feedback), penerima kabar dari monitoring jaringan dan jadwal teknisi, serta penyimpanan data sendiri.
- **Tugas otomatis:** kabar proaktif saat ada gangguan, untuk menjawab masalah silent maintenance, plus hitung KPI tiap malam.
- **Dashboard tim MyRepublic:** 5 layar, yaitu masuk, KPI, gangguan aktif, riwayat percakapan, dan knowledge base.
- **Ukuran:** 26 file rencana, 19 endpoint, dan 3 alur: Wi-Fi putus sampai teknisi datang, kabar proaktif, dan serah terima ke CS.

**Teknologi yang saya pilih:** server Node.js + Express, database Postgres, dan dashboard Next.js. Ini pilihan saya sendiri, bukan dari use case.

**Asumsi utama:**
- Agen AI bisa memanggil server buatan tim.
- Pelanggan dikenali dari nomor WhatsApp.
- MyRepublic sudah punya CRM, monitoring jaringan, sistem tiket, jadwal teknisi, dan konsol CS.

**Review desain menyisakan 4 pertanyaan terbuka** (tombol **Review** di peta):
1. Bagaimana Meta Business Agent memanggil sistem luar?
2. Sistem MyRepublic mana saja yang punya API?
3. Apakah notifikasi proaktif boleh dikirim ke semua pelanggan di area terdampak? Pesan template WhatsApp butuh persetujuan pelanggan dan ada biayanya.
4. Knowledge base dikelola di dashboard tim atau langsung di sisi Meta?

Pertanyaan 1 dan 2 bisa dibawa ke mentorship teknis Meta hari ini pukul 16.00.

**Yang perlu Anda tahu:**
- Sambungan "chat pelanggan" dari WhatsApp ke Meta Business Agent saya hapus dari peta. Sambungan antara dua layanan luar membuat tata letak peta gagal ditampilkan.
- Tiap bagian di peta punya tombol **Build this with Claude**. Kotak Ask bisa dipindah ke mode **Change** untuk mengubah rencana, misalnya "tambahkan fitur refund".
- `floorplan/plan.json` dan `floorplan/architecture.json` bisa Anda edit sendiri atau minta saya ubah. Ringkasan kebutuhannya ada di [docs/prd.md](docs/prd.md).
- Folder `floorplan/` tidak ikut ke git.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit, floorplan:floorplan


### Renaldy, 01.09

berikan juga pemaham ya soalnya saya blm begitu apaham apa yg ad adi case lomba ini dan tujuan dari lomba ini dan syarat kenapa wajib menggunakanw a untuk lomba ini


### Claude, 01.10

- _Langkah: Read the recap sections on goals, key data and WhatsApp_
- _Langkah: Search the transcript and recap for why WhatsApp is required_
- _Langkah: Read the transcript around the organizer's WhatsApp remarks_

Semua jawaban di bawah saya ambil dari rekap dan transkrip live. Angka dalam kurung adalah menit rekaman.

##### 1. Lomba ini sebenarnya apa?

**Martech** adalah singkatan dari *marketing technology*, yaitu teknologi untuk berhubungan dengan pelanggan. Lomba ini diadakan oleh **1ENGAGE** (bagian dari Sinar Mas) bersama **Meta**. Pesertanya 422 tim mahasiswa S1.

Peserta tidak membuat aplikasi bebas. Bayangkan seperti konsultan: tiap perusahaan datang membawa satu masalah nyata. Anda memilih satu, lalu merancang solusinya dengan satu alat wajib, yaitu **Meta Business Agent di WhatsApp**. Ada 6 perusahaan, dan Anda memilih **MyRepublic**.

Untuk sekarang yang dikumpulkan hanya **proposal**, bukan aplikasi. Prototipe baru dibuat di fase 3, saat akses API Meta diberikan (19:31, 27:14).

##### 2. Apa tujuan lombanya?

| Pihak | Yang mereka cari |
|---|---|
| Meta | Ide pemakaian Meta Business Agent untuk bisnis nyata. Fokus teknologi lomba ini memang alat itu (15:40) |
| Perusahaan mitra (MyRepublic dan lainnya) | Solusi untuk masalah mereka sendiri |
| 1ENGAGE | Bisnis mereka adalah solusi WhatsApp dan komunikasi pemasaran (12:39) |
| Peserta | Mentorship, sertifikat, exposure ke Sinar Mas dan Meta, dana pengembangan USD 4.799 untuk tim pemenang |

Baris Meta dan perusahaan mitra adalah tafsiran saya dari isi acara. Penyelenggara tidak mengatakannya dengan kalimat persis seperti itu.

##### 3. Kenapa wajib pakai WhatsApp?

1. **Alat yang dilombakan memang berjalan di WhatsApp.** Meta Business Agent adalah agen AI buatan Meta untuk WhatsApp. Prototipe boleh dibantu AI lain seperti ChatGPT atau Gemini, tetapi kanal utamanya tetap WhatsApp dengan Meta Business Agent (42:51).
2. **Pelanggan Indonesia sudah ada di WhatsApp.** Kata penyelenggara: dulu pakai surat, email, lalu telepon, sekarang semuanya pakai WhatsApp dan terhubung dengan AI (21:05). Contoh dari use case Multifinance: tagihan lewat SMS dan email tidak dibaca orang.
3. **Satu chat cukup untuk seluruh perjalanan pelanggan.** Mulai dari mengenal produk, bertanya, membeli, sampai layanan purnajual, semuanya bisa di WhatsApp (29:37). WhatsApp punya lebih dari 2 miliar pengguna.

##### 4. Case MyRepublic dengan analogi

Bayangkan aplikasi pesan-antar makanan. Anda tahu kurir sedang di mana, kapan sampai, dan kalau terlambat Anda dikabari. Kalau Wi-Fi MyRepublic mati, yang terjadi justru kebalikannya: pelanggan menelepon ke sana-sini, antre, mengulang langkah yang sama, dan tidak dikabari apa-apa. Akhirnya pelanggan kesal lalu pindah ke ISP lain.

| Sekarang | Dengan agen di WhatsApp |
|---|---|
| Menghubungi banyak kanal dan antre | Satu chat WhatsApp, langsung dijawab |
| Mengulang troubleshooting dasar ke tiap petugas | Agen memandu sekali, hasilnya tercatat di tiket |
| Tidak tahu ada gangguan atau perbaikan | Dikabari lebih dulu, lengkap dengan estimasi pulih |
| Tidak tahu teknisi kapan datang | Dapat kabar teknisi berangkat, tiba, atau terlambat |

Tugas tim Anda adalah meyakinkan juri lewat proposal bahwa ide ini mengatasi masalah itu. Bobot penilaian terbesar ada di solusi dan value proposition, 20%.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit, belajar-dari-nol

Coba jelaskan dengan kata-kata Anda sendiri dalam 1-2 kalimat: kenapa MyRepublic lebih cocok melayani pelanggan lewat WhatsApp daripada lewat aplikasinya sendiri?


### Renaldy, 01.13

jelaskan juga tentnang permodelan yang bakal kita guankan isinya apa saja machine leraningnya apa saja yang digunakan dan kaitann dair modelnya itu gmna dan cara membuatnya jadi floorplannya bakal luas dan benar benar membantu saya mengerjakan dan belajar juga jadi bisa belaajr tnenag model dll dan bisa memahami isi lomba sambil mengerjakan lomba

jelaskan juga tentnang permodelan yang bakal kita guankan isinya apa saja machine leraningnya apa saja yang digunakan dan kaitann dair modelnya itu gmna dan cara membuatnya jadi floorplannya bakal luas dan benar benar membantu saya mengerjakan dan belajar juga jadi bisa belaajr tnenag model dll dan bisa memahami isi lomba sambil mengerjakan lomba

smeua yang saya blg dari tadi dan sblnnya itu kamu masukkan ke floorplannya


### Claude, 01.15

Saya muat skill wajib dulu, ditambah skill untuk merancang pipeline ML. Setelah itu saya baca bagian rekap yang belum ada di konteks.

Skill sudah dimuat. Sekarang saya baca bagian jadwal dan tahapan di rekap supaya tanggal di materi belajar tepat.

- _Langkah: Read the dates, selection stages, and MyRepublic sections of the recap_

Data sudah lengkap. Saya tulis enam materi belajar di `docs/belajar/`.

- _Langkah: Write the six learning guides into docs/belajar_

Materi selesai. Sekarang saya tambahkan bagian model ML, layar pelanggan berisiko, dan file panduan ke `plan.json`.

- _Langkah: Add ML, at-risk screen, and guide files to the floorplan plan_
- _Langkah: Expand the floorplan architecture with learning details, ML parts, flows, and tour, then refresh_

Refresh bersih: 51/51 file dan 20/20 route punya deskripsi, 0 masalah penting. Sekarang saya cek hasilnya di browser.

- _Langkah: Start or reuse the floorplan map server without opening a browser_

Saya sudah menambahkan semua isi diskusi kita ke floorplan, termasuk penjelasan model ML-nya. Peta terbuka di browser, http://127.0.0.1:4378, dan tampil normal. Error di console berasal dari pemuatan sebelumnya, bukan dari peta yang sekarang.

**Isi yang ditambahkan**

| Bagian | Isi |
|---|---|
| **Panduan lomba dan belajar** (bagian baru) | 6 materi di `docs/belajar/`: [00 mulai di sini](docs/belajar/00-mulai-di-sini.md), [01 lomba dan kenapa wajib WhatsApp](docs/belajar/01-lomba-dan-tujuan.md), [02 case MyRepublic](docs/belajar/02-case-myrepublic.md), [03 proposal dan penilaian](docs/belajar/03-proposal-dan-penilaian.md), [04 model ML](docs/belajar/04-model-dan-machine-learning.md), [05 rencana kerja](docs/belajar/05-rencana-kerja.md). Rekap kick-off dan draf diagram juga ikut masuk |
| **Model dan analitik** (bagian baru) | 13 file rencana di `ml/`: penyiapan data, model churn, deteksi lonjakan keluhan, dua model opsional, dan uji agen AI |
| Semua kotak lama | Bagian "details" sekarang berisi konsep yang perlu dipelajari dan bagian proposal yang terkait |
| Layar baru | Halaman pelanggan berisiko, untuk tim CS |
| Flow baru | "Belajar model": dari data sampai skor risiko |
| Tur "Start here" | 8 pemberhentian, mulai dari isi lomba sampai hasilnya untuk tim |

**Model yang dipakai, singkatnya**

1. **LLM Meta Business Agent.** Model ini disediakan Meta, jadi tim tidak melatihnya. Tim mengatur perilakunya lewat tiga hal: instruksi, knowledge base, dan aksi ke server tim.
2. **Skor risiko churn.** Model ini menebak pelanggan mana yang kemungkinan berhenti berlangganan. Mulai dari regresi logistik, lalu dibandingkan dengan LightGBM. Hasilnya dipakai untuk bagian KPI di proposal.
3. **Deteksi lonjakan keluhan.** Model ini menandai area yang keluhannya tiba-tiba naik, memakai z-score per area per jam. Tanda itu memicu kabar proaktif ke pelanggan, setelah dicek dulu oleh tim.
4. **Model opsional:** deteksi frustrasi pelanggan dan prediksi waktu pulih.

Untuk proposal tanggal 31 Desember, model cukup dirancang dan tidak perlu dilatih. Materi 04 menjelaskan konsep tiap model, analogi, langkah membuatnya, cara mengukurnya, dan daftar istilah.

**Yang perlu diperhatikan**

- Model buatan tim butuh data historis dari MyRepublic. Saya belum tahu apakah data itu tersedia, jadi pertanyaannya sudah masuk ke tombol Review di peta. Selama belum ada, bisa dipakai data sintetis.
- Tombol Review sekarang berisi 6 pertanyaan terbuka. Bawa pertanyaan itu ke tech mentorship Meta hari ini jam 16.00 WIB.
- Cara Meta Business Agent memanggil aksi ke server tim belum saya cek di dokumentasi Meta.

Saran urutan baca: mulai dari tur "Start here" di peta, lalu materi 01 sampai 04.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit, ecc:mle-workflow, floorplan:floorplan, belajar-dari-nol


### Renaldy, 13.58

coba bac asaya menambahkan sldie baru hasil mentoring


### Claude, 13.58

- _Langkah: List files changed recently, excluding generated map and guides_
- _Langkah: List files changed recently, excluding generated map and guides_

Ada 12 foto WhatsApp, diambil pukul 13.11 sampai 13.31. Saya baca semuanya berurutan dari jam paling awal.

Saya sudah membaca ke-12 foto (diambil pukul 13.11 sampai 13.31). Isinya deck Meta "Meta Business Agent Platform on WhatsApp", slide 7–13, 18, 20, 23, 24, ditambah satu slide pembuka. Slide 14–17, 19, 21, dan 22 tidak ada di foto.

##### Isi slide

| Slide | Inti |
|---|---|
| Pembuka | 5 pilar "agentic economy": identitas, relasi, messaging, commerce, model AI |
| 7 | Pasar conversational commerce: USD 12,6 miliar (2026) menjadi 22,6 miliar (2031), tumbuh 12% per tahun. Ada 1 miliar percakapan bisnis per hari di platform Meta. Sekitar 80% orang dewasa online mengirim pesan ke bisnis minimal seminggu sekali (survei Kantar, Indonesia ikut sampel) |
| 8 | Hanya 30% CEO yakin pendapatannya tumbuh. 73% mengakui ada jarak antara ambisi AI dan penerapannya. 88% organisasi sudah memakai AI |
| 9 | 62% orang memilih chat AI lebih dulu, 68% merasa agen AI membantu, 74% nyaman memakai AI dengan brand |
| 10 | Masalah bisnis: follow-up terlambat, tim support kelelahan dan biaya naik, kanal terpisah sehingga pelanggan harus mengulang cerita, pembelian tertunda |
| 11 | Keunggulan platform: 3,5 miliar pengguna, personalisasi dari konteks, **proactive re-engagement** (pemicu otomatis seperti follow-up setelah pembelian), **cross-session memory** (pelanggan lama dikenali), template native, enterprise-ready (ISO 27001, GDPR, CCPA) |
| 12 | Agen aktif 24/7, **serah terima ke manusia saat perlu**, terhubung dengan sistem yang sudah ada |
| 13, 18 | Contoh Zoomture: iklan click-to-WhatsApp, lalu rekomendasi, lalu pemicu otomatis untuk re-engagement |
| 20 | Industri yang dicontohkan: retail, travel, F&B, otomotif |
| 23 | Movida: rental mobil lengkap di chat, autentikasi pihak ketiga, form native, pembayaran, pelanggan lama dikenali |
| 24 | Deliveroo: menarik kembali pelanggan yang sudah menghapus aplikasi, 20+ integrasi API (ketersediaan real-time, lokasi) |

##### Kaitannya dengan rencana MyRepublic

1. **Pain point kita dikuatkan langsung oleh Meta.** Slide 10 menyebut "pelanggan harus mengulang di tiap kanal", sama dengan fragmented support. "Support kelelahan" sama dengan live agent yang terbatas. Kedua poin ini bisa dikutip di bagian Problem Statement proposal.
2. **Fitur di floorplan cocok dengan kemampuan resmi platform.** Kabar proaktif sesuai dengan proactive re-engagement (slide 11). Mengenali pelanggan sesuai dengan cross-session memory. Serah terima ke CS sesuai dengan human handoff (slide 12). Hal ini memperkuat kriteria Meta Technology Implementation (bobot 15%).
3. **Ada celah pasar.** Telco atau ISP tidak muncul di daftar industri slide 20, padahal Deliveroo menunjukkan bahwa menarik kembali pelanggan yang hilang memang berjalan. Ini bisa dipakai untuk Market Opportunity dan mendukung model churn.
4. **Angka untuk proposal.** Statistik slide 7–9 bisa dipakai di bagian 2. Perlu dicatat, sebagian sumbernya studi yang dipesan Meta sendiri, jadi cantumkan sumbernya apa adanya.
5. **Pertanyaan terbuka yang belum terjawab.** Slide hanya bilang platform "terhubung dengan sistem yang sudah ada" dan Deliveroo punya 20+ integrasi API. Cara teknis agen memanggil server kita tetap belum jelas. Pertanyaan ini masih perlu diajukan di sesi tanya jawab.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit

Mau saya masukkan isi slide ini ke rekap.md, materi belajar, dan floorplan?


### Renaldy, 13.59

Ya, masukkan


### Claude, 13.59

- _Langkah: List recap headings and read its header_

Slide 13, 23, dan 24 kelihatannya sudah ada di rekap kick-off. Saya cek dulu supaya tidak dobel.

- _Langkah: Read existing Meta Business Agent and case study recap sections_

Slide 13, 23, dan 24 sudah tercatat di rekap kick-off, jadi tidak saya tulis ulang. Bagian baru berisi slide pembuka, 7–12, 18, dan 20, ditambah rujukan ke tiga slide tadi.

- _Langkah: Insert the Meta mentoring section into the recap before Twibbon_

Rekap selesai. Sekarang materi belajar 01, 02, 03, dan 04.

- _Langkah: Add mentoring takeaways to learning guides 01 to 04_

Materi selesai. Sekarang floorplan: perbarui catatan di kotak agen Meta, kabar otomatis, serah terima ke CS, dan panduan, lalu rebuild.

- _Langkah: Add mentoring notes to floorplan nodes and open question, then refresh_

Build bersih. Terakhir saya cek di browser bahwa catatan mentoring benar-benar tampil di peta.

Server peta ternyata sudah mati. Saya nyalakan lagi, lalu cek ulang.

- _Langkah: Restart the floorplan map server in the background_

Slide mentoring sudah masuk ke rekap, materi belajar, dan floorplan. Peta di http://127.0.0.1:4378 memuat ulang tanpa error, dan catatan mentoring tampil di dalamnya. Server peta tadi sudah mati, jadi saya nyalakan lagi.

**rekap_live/rekap.md**
- Ada bagian baru "Tech mentorship Meta (16 Des 2026)", tepat sebelum Twibbon.
- Isinya slide pembuka, slide 7–12, 18, dan 20. Tiap slide punya gambar, tabel angka, dan sumbernya.
- Slide 13, 23, dan 24 tidak ditulis ulang karena isinya sama dengan slide kick-off; bagian ini hanya menautkan ke catatan yang lama.
- Penutup bagian ini menjelaskan kaitannya dengan MyRepublic.
- Nama file foto tidak saya ubah.

**docs/belajar**

| Materi | Tambahan |
|---|---|
| 01 Lomba | Angka pasar dan kebiasaan pelanggan. Ternyata wajib WhatsApp bukan hanya aturan lomba, karena pelanggan memang sudah memilih chat |
| 02 Case | Slide 10 Meta menyebut masalah yang sama dengan pain point MyRepublic. Telco dan ISP juga belum ada di contoh industri Meta |
| 03 Proposal | Tabel bahan per bagian proposal (2, 3, dan 5), dengan catatan bahwa sebagian sumber angka adalah studi yang dipesan Meta sendiri |
| 04 Model | Kemampuan yang sudah ada di platform Meta, jadi tidak perlu dibangun tim: mengenali pelanggan lama dan pemicu pesan otomatis |

**floorplan**
- Catatan mentoring ditambahkan ke kotak agen Meta, kabar otomatis, konsol CS, dan panduan.
- Pertanyaan di tombol Review tentang cara agen memanggil sistem luar saya perbarui. Slide hanya menyebut "terhubung dengan sistem yang sudah ada" tanpa menjelaskan caranya, jadi pertanyaan ini tetap terbuka.

Ringkasan juga saya simpan di claude-mem.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit, floorplan:floorplan


### Renaldy, 15.24

kamu sudah menjelaskan secara rinci di floorpoint nya ? jadi saya hanya perlu baca bagian kanan utnuk emngerti dan me,ihat jalurnya saja ?


### Claude, 15.24

Saya cek dulu isi panel kanan di peta supaya jawabannya pasti.

Belum sepenuhnya. Panel kanan cukup untuk memahami gambaran besar dan jalurnya, tetapi materi belajar yang rinci ada di file terpisah.

**Isi panel kanan saat sebuah kotak diklik** (saya cek di kotak "Model dan analitik")
- Ringkasan satu kalimat.
- Penjelasan bagian itu: konsep singkat dan kaitannya ke proposal, termasuk catatan dari mentoring Meta.
- Daftar isi bagian itu, dengan satu kalimat untuk tiap file.
- Bagian lain yang terhubung dengannya, plus pertanyaan terbuka.

**Yang tidak ada di panel kanan**
- Analogi, langkah membuat model, metrik, daftar istilah, dan soal cek pemahaman. Semua ini ada di `docs/belajar/00` sampai `05`.
- Angka lengkap dan gambar slide. Ini ada di `rekap_live/rekap.md`.
- Kalau kotak file `docs/belajar/...` diklik di peta, yang muncul hanya deskripsi satu kalimat, bukan isi filenya.

**Cara membaca yang paling efektif**
1. **Start here**: tur 8 langkah untuk gambaran umum.
2. **Flows**: jalur "Wi-Fi putus", "Kabar proaktif", "Eskalasi CS", dan "Belajar model". Ini menunjukkan alurnya langkah demi langkah.
3. Klik kotak yang membuat Anda penasaran, lalu baca panel kanan.
4. Kalau butuh detail, buka materi yang ditunjuk panel. Contohnya, untuk model buka [04-model-dan-machine-learning.md](docs/belajar/04-model-dan-machine-learning.md).

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit, floorplan:floorplan

Mau saya salin isi materi rinci ke panel kanan tiap kotak, supaya Anda cukup membaca peta saja tanpa membuka file lain?


### Renaldy, 15.26

oh gitu flownya jadi sebaijnya saya sudah coba tadi jika saya ingin tahu harus click dulu kan sherausnya kamu tambahkan step tambahan asumsi saya tidak begitu emmahami jadi saya tidka perlu double click utnuk melihat isinya jadi flow ataus tepnya sduah mengarahkan ke sana dluan jadi saya tidka perlu double click


### Claude, 15.26

Saya pahami: tiap langkah di tur dan flow harus sudah memuat penjelasannya sendiri, tanpa perlu klik kotak dulu. Saya cek dulu batas panjang catatan langkah di format floorplan.

- _Langkah: Search the floorplan schema for tour and flow step rules_
- _Langkah: Print current flows, node ids, and planned file paths_

Format floorplan tidak membatasi panjang catatan langkah. Saya tulis ulang menjadi 7 flow bernomor sesuai urutan baca, masing-masing langkahnya sudah lengkap untuk pemula. Tur juga saya perpanjang.

- _Langkah: Apply the rewritten tour and flows, then rebuild the map_

Build bersih tanpa peringatan. Sekarang saya cek di browser: apakah catatan panjang tampil utuh di langkah flow tanpa perlu klik kotak.

Sudah saya ubah. Penjelasan lengkap sekarang ada langsung di tiap langkah tur dan flow, jadi Anda tidak perlu mengklik kotak lagi.

**Cara pakai:** tekan tombol **Flows** di atas, pilih flow mulai dari nomor 1, lalu tekan **›** atau panah kanan di keyboard untuk pindah langkah. Kamera otomatis bergeser ke kotak yang sedang dibahas, dan penjelasannya muncul di kartu bagian atas.

| Flow | Isi | Langkah |
|---|---|---|
| 1. Pahami lomba, case, dan arah solusi | Apa lombanya, kenapa wajib WhatsApp, masalah MyRepublic, bobot penilaian, jadwal | 7 |
| 2. Wi-Fi putus sampai teknisi datang | Alur sistem dari pesan pertama sampai teknisi datang, sambil menjelaskan istilah seperti tool calling, tiket, dan webhook | 7 |
| 3. Kabar proaktif | Dari mana kabar gangguan berasal sampai pesan diterima pelanggan | 5 |
| 4. Serah terima ke CS | Kapan agen menyerahkan ke manusia dan apa yang ikut dikirim | 4 |
| 5. Belajar model risiko churn | Fitur, label, data leakage, pelatihan, AUC dan precision, sampai dipakai CS | 6 |
| 6. Belajar deteksi lonjakan keluhan | Rumus z-score dengan contoh angka, cara menguji, dan cara memakainya | 4 |
| 7. Menyusun proposal | Tiap bagian proposal, bobot nilainya, dan bagian peta yang menjawabnya | 7 |

Tur **Start here** juga saya tulis ulang menjadi 8 pemberhentian dengan penjelasan lengkap. Setelah tur selesai, flow 1 langsung berjalan.

Saya sudah mengecek tampilannya di browser. Di layar selebar laptop, penjelasan terpanjang terbaca utuh di kartu. Kalau jendelanya sempit, ujung teks bisa tertutup kotak Ask di bawah, jadi buka peta di jendela yang lebar.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, prompt-audit, floorplan:floorplan, belajar-dari-nol


## 17-12-2026


### Renaldy, 17.30

MBA sudah ada di notulen ini?


### Claude, 17.30

Sudah. Di [rekap.md](rekap_live/rekap.md) MBA ditulis lengkap sebagai "Meta Business Agent", bukan singkatan "MBA".

| Bagian | Baris |
|---|---|
| Jadwal tech mentorship 16 Des (fitur dan use case MBA) | [20](rekap_live/rekap.md:20) |
| Prototipe dibuat di fase 3, saat akses API MBA diberikan | [43](rekap_live/rekap.md:43) |
| Slide 2: Meta Business Agent Use Cases, beserta definisinya | [87–91](rekap_live/rekap.md:87) |
| Tantangan tiap use case, termasuk MyRepublic | [131](rekap_live/rekap.md:131) |
| Syarat wajib WhatsApp + MBA sebagai kanal utama | [199](rekap_live/rekap.md:199), [204](rekap_live/rekap.md:204) |
| Bahan belajar: MBA di WhatsApp | [216](rekap_live/rekap.md:216) |
| Funnel management, engagement, cross-session memory | [244](rekap_live/rekap.md:244), [259](rekap_live/rekap.md:259) |
| Studi kasus Trendyol, Movida, Deliveroo | [273](rekap_live/rekap.md:273), [287](rekap_live/rekap.md:287), [305](rekap_live/rekap.md:305) |
| Keamanan dan integrasi enterprise | [319](rekap_live/rekap.md:319) |
| Tech mentorship Meta 16 Des: MBA Platform on WhatsApp, slide 11 (pembeda platform) | [332](rekap_live/rekap.md:332), [395](rekap_live/rekap.md:395) |
| Format proposal: bagian 1 dan 3 wajib membahas MBA | [479–481](rekap_live/rekap.md:479) |

Saya tidak menambahkan singkatan "MBA" ke rekap. Satu hal belum dijelaskan materi mana pun: bagaimana MBA secara teknis memanggil sistem luar.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines


## 21-12-2026


### Renaldy, 15.04

https://youtu.be/LLadaRiDKKM?si=r-4_NcQv6Af1gDQj

cara buatnya gmna ? kamu sebagai sutradara


### Claude, 15.05

- _Langkah: List already-indexed videos_
- _Langkah: List already-indexed videos_
- _Langkah: Download and analyze the YouTube video frames and transcript_
- _Langkah: Analyze second YouTube video frames and transcript_
- _Langkah: Analyze third YouTube video frames and transcript_

I'm analysing all three videos in the background. I'll put the director's breakdown together once they finish.

Video 1 tidak bisa diunduh (YouTube menolak dengan 403/429), jadi saya baca deskripsi dan bab-babnya lewat browser. Sekarang saya cek video 2 dan 3.

Transkrip video 2 sudah terbaca. Sekarang video 3, lalu transkrip video 1.

Transkrip video 1 dan 3 tidak bisa dimuat. Saya cek hasil unduhan di latar belakang, lalu langsung menyusun jawaban.

- _Langkah: Check the two remaining video download results_

Cara membuatnya sama di ketiga video: **naskah → voice over → skill AI membuat animasi 3D bergaya Roblox dari voice over itu → render**. Yang berbeda hanya alatnya. Saya tidak bisa menonton gambarnya karena YouTube memblokir unduhan (HTTP 403/429). Jadi ringkasan ini berasal dari transkrip video 2 serta deskripsi dan daftar bab video 1 dan 3.

##### Apa yang dipakai tiap video

| Video | Alat | Skill | Catatan |
|---|---|---|---|
| 1. Ridwan Tamami (15:05) | Claude Code, ChatGPT untuk naskah, Google AI Studio untuk voice over | RobMotion (lynk.id) | Bisa 16:9 dan 9:16. Disarankan Claude Pro |
| 2. Chand Eze (4:48) | Claude di web (bukan aplikasi), model Sonnet 5 | "animasi Roblox by Chand Eze" (Mediafire), dipasang lewat menu Plugin | Akses internet harus dinyalakan di Pengaturan → Kemampuan. Render sekitar 20 menit |
| 3. Enrai Dev (5:33) | Google Antigravity | skill GitHub `enraidev/roblox-animati...` dengan 5 gaya (`/roblox3d`, `/roblox-story` dengan lip-sync, dll.) | Keluaran 1080x1920, caption kuning, ekspresi wajah, efek suara |

Di balik layar, skill itu menulis kode **Three.js** untuk karakter balok, kamera, dan latar, lalu merender videonya. Durasi animasi mengikuti panjang voice over.

##### Sebagai sutradara: resepnya

###### 1. Format cerita "Di kota ini…" (yang sedang viral)

| Beat | Detik | Isi |
|---|---|---|
| Aturan dunia | 0–4 | Satu kalimat aturan aneh: "Di kota ini, kalau kamu ___, maka ___" |
| Tokoh | 4–8 | Tokoh dan kebiasaan buruknya |
| Pemicu | 8–14 | Tokoh lain datang dan meminta atau mengajak sesuatu |
| Eskalasi | 14–24 | Akibatnya membesar dan terlihat jelas, misalnya tubuh membesar atau warna memudar |
| Titik balik | 24–30 | Tokoh sadar karena melihat orang lain sedih |
| Pembalikan | 30–36 | Ia berbuat baik, lalu akibatnya hilang |
| Pesan | 36–40 | Satu kalimat moral yang pendek |

Contoh video 2 memakai pola ini persis: menyimpan kue sendirian membuat tubuh membesar, lalu berbagi membuatnya menyusut.

###### 2. Contoh naskah dan daftar shot (cerita orisinal, 9:16, sekitar 35 detik)

| Shot | Kamera | Visual | Voice over |
|---|---|---|---|
| 1 | Wide, kamera turun ke kota | Kota balok berwarna cerah | "Di kota ini, setiap kali kamu marah, warnamu hilang." |
| 2 | Medium | Raka berwarna oranye cerah menendang batu | "Raka gampang sekali marah." |
| 3 | Close-up wajah | Bola temannya mengenai kepala Raka, alisnya turun | "Sedikit saja diganggu…" |
| 4 | Low angle | Tubuh Raka memudar menjadi abu-abu sementara orang lain tetap berwarna | "…warnanya mulai pudar." |
| 5 | Wide | Raka abu-abu sendirian, teman-temannya menjauh | "Lama-lama, tidak ada yang mau main dengannya." |
| 6 | Close-up | Temannya mengulurkan bola sambil tersenyum | "Sampai Dimas datang dan mengajaknya main lagi." |
| 7 | Medium, kamera mengitari | Raka tertawa, warnanya kembali dari kaki ke kepala | "Raka tersenyum, dan warnanya kembali." |
| 8 | Wide, kamera mundur | Kota penuh warna, keduanya bermain | "Ternyata yang membuat kita berwarna adalah orang di sekitar kita." |

**Arahan visual:**
- Satu warna untuk tiap tokoh.
- Eskalasi harus terlihat tanpa suara, karena banyak orang menonton tanpa suara.
- Caption kuning tebal di sepertiga bawah layar.

**Arahan suara:**
- Voice over narator tenang, sedikit lebih lambat dari bicara biasa.
- Musik lembut, lalu satu efek suara di momen eskalasi dan pembalikan.

###### 3. Urutan produksi

1. Ide dan naskah. Minta ke Claude: "buat 5 ide cerita 'Di kota ini…' dengan moral untuk anak, durasi 35 detik". Pilih satu.
2. Voice over. Masukkan naskah ke Google AI Studio (text-to-speech), lalu unduh audionya.
3. Animasi. Unggah voice over ke skill, lalu tulis "Ini voice over-nya, buatkan videonya 9:16".
4. Revisi, satu hal per permintaan. Contoh: "shot 4 kameranya low angle", "caption lebih besar".
5. Render final, lalu unggah.

##### Peringatan

- **Skill dari Mediafire, lynk.id, atau GitHub adalah kode pihak ketiga yang bisa menjalankan perintah.** Periksa isinya dulu sebelum dipasang. Saya tidak memasangnya tanpa "ya" dari Anda.
- Pakai karakter balok buatan sendiri. Jangan pakai logo, aset, atau nama Roblox di judul. "Gaya Roblox" aman, merek dagangnya tidak.

Saya juga bisa membuat animasi contoh di atas langsung di sini dengan Claude Code (Three.js + ffmpeg) tanpa skill pihak ketiga, tetapi voice over tetap Anda buat di Google AI Studio.

Mau saya buatkan animasinya di sini, atau Anda pakai skill dari salah satu video?

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, watching-videos


### Renaldy, 15.10

kamu sebagai sutradara full, menejlasakan dari atributnya semuanya yang dibutuhkans ecara lengkap jadi ketika saya berikan ke teman saya dari antigravity bisa langsung generate vidio


### Claude, 15.12

Repo-nya ketemu, `enraidev/roblox-animation-free-skill`. Sekarang saya baca README-nya.

Brief sutradaranya sudah jadi: [video_animasi/brief-sutradara-roblox3d.md](video_animasi/brief-sutradara-roblox3d.md). Teman Anda cukup menyalin kotak prompt di **Bagian 2** ke chat Antigravity dan mengirimnya. Skill membuat suara narator dan videonya sendiri, jadi tidak perlu menyiapkan file suara.

Ceritanya orisinal: **"Di kota ini, setiap kali kamu bohong, tubuhmu langsung membeku."** Raka berbohong soal PR lalu membeku, dan baru bisa bergerak lagi setelah mengaku jujur. Durasinya sekitar 30 detik, 9:16.

| Bagian | Isi |
|---|---|
| 1 | Persiapan komputer (Node, Python, FFmpeg, Chrome/Edge) dan kalimat untuk memasang skill |
| 2 | **Prompt siap tempel**: aturan, naskah, tokoh, set, 12 shot, QA, render |
| 3–6 | Identitas proyek, tokoh dengan kode warna, isi `hero.json`, lokasi, properti, naskah, suara |
| 7–9 | Daftar shot (kamera, aksi, ekspresi, efek suara, teks), caption, tabel efek suara |
| 10–12 | Cek kualitas, prompt revisi, judul, caption, tagar, sampul |
| 13 | Risiko dan batasan |

Saya pakai skill `/roblox3d` dari repo `enraidev/roblox-animation-free-skill`, yaitu skill di video ketiga. Semua nama set, tokoh, ekspresi, gerakan, kamera, dan efek suara di brief saya cocokkan dengan dokumentasi resmi skill itu, jadi Antigravity bisa langsung memakainya.

- **Belum dicoba dirender.** Brief ini disusun dari dokumentasi skill. Posisi tokoh dan nilai kamera diserahkan ke Antigravity.
- **Kode skill belum saya periksa.** Skill ini akan menjalankan `npm install`, `pip install`, dan skrip lain di komputer teman Anda, jadi sebaiknya ia membaca repo-nya dulu.
- Efek "membeku" berupa pose diam, bukan tubuh berubah menjadi es.
- Musik latar tidak ada di skill ini. Kalau ingin musik, tambahkan sendiri di CapCut.

Skill: cara-berpikir-claude, superpowers:using-superpowers, karpathy-guidelines, watching-videos


### Renaldy, 15.16

kirim keisni file nya apasaja


### Claude, 15.16

- _Langkah: Extract the Antigravity prompt and script into separate text files_
- _Langkah: Check the end of the extracted prompt file_

Saya kirim 3 file. Ketiganya ada di folder `video_animasi/`.

| File | Isi | Kapan dipakai |
|---|---|---|
| [prompt-antigravity.txt](prompt-antigravity.txt) | Prompt lengkap: perintah `/roblox3d`, aturan, naskah, tokoh, set, 12 shot, QA, render | **Wajib.** Teman Anda salin semua isinya ke chat Antigravity, lalu kirim |
| [naskah.txt](naskah.txt) | 11 kalimat naskah saja | Hanya kalau teman Anda ingin membuat suara sendiri, misalnya di Google AI Studio, lalu mengunggah file suaranya ke Antigravity |
| [brief-sutradara-roblox3d.md](brief-sutradara-roblox3d.md) | Brief lengkap: persiapan komputer, tokoh, shot, efek suara, cek kualitas, prompt revisi, bahan unggah | Bacaan pegangan dan tempat mencari prompt revisi |

Isi prompt dan naskah saya ambil langsung dari brief, jadi ketiganya sama persis.

Skill: cara-berpikir-claude, karpathy-guidelines


### Renaldy, 15.18

transcript live yang mana?


### Claude, 15.18

Hanya ada satu transkrip: [rekap_live/transkrip_otomatis.txt](../rekap_live/transkrip_otomatis.txt). Isinya live **kick-off Martech Hackathon 14 Des 2026**, dipotong sebelum sesi tanya jawab. Rekaman suaranya ada di [audio_live.m4a](../rekap_live/audio_live.m4a), dan rangkumannya di [rekap.md](../rekap_live/rekap.md). Kode waktu seperti (19:31) di rekap merujuk ke rekaman ini.

**Tech mentorship Meta 16 Des tidak punya transkrip.** Bagian itu di rekap ditulis hanya dari 12 foto slide yang Anda kirim (`slide/WhatsApp Image 2026-12-16 …`), jadi ucapan pembicaranya tidak tercatat. Kalau ada rekaman atau link videonya, kirim ke sini dan saya buatkan transkripnya.

Skill: cara-berpikir-claude


### Renaldy, 15.20

coba kirim kesini sayta gabisa buka


### Claude, 15.20

Saya kirim dua file:

- `transkrip_otomatis.txt`: transkrip mentah live kick-off 14 Des.
- `rekap.md`: rangkuman yang sudah dirapikan.

Tautan sebelumnya tidak bisa dibuka karena folder kerja sesi pindah ke `video_animasi`. Itu membuat alamat `../rekap_live/...` tidak ketemu.

Rekaman suaranya, `audio_live.m4a`, belum saya kirim. Bilang saja kalau mau sekalian.

Skill: cara-berpikir-claude


### Renaldy, 15.24

kita menggunakan live pertama jadinya bakal seperti apa sutradaranya kamu materi kita isi materinya dari live transcript yg ktia bahas sblnnya jadi mau ktia jadikan vidio roblox gitu, jadi maunay semenit saja lama vidionya kamu sebagai sutradara men dircect erakaman ai nya gmna ?

kmau sudah lihat yt yang 3 saya kirim itu kan sbegai referensi ai vidio roblox nya ?


### Claude, 15.25

Fakta dari rekap sudah cukup. Sekarang saya tulis naskah 60 detik dan daftar shot-nya.

Brief sudah jadi. Sekarang saya buat file prompt siap tempel dan file naskahnya.

- _Langkah: Create the kick-off script and ready-to-paste Antigravity prompt files_

Saya sudah kirim 3 file untuk video 1 menit tentang live kick-off. Teman Anda cukup menyalin isi **`prompt-antigravity-live-kickoff.txt`** ke Antigravity lalu mengirimnya.

**Konsep sutradara:** "Di kota ini, toko yang lambat membalas chat langsung ditinggal pelanggannya."

- **Benang merah:** di awal, pembeli meninggalkan toko Pak Budi karena chatnya tidak dibalas. Raka dan timnya lalu ikut hackathon untuk membuat agen AI di WhatsApp. Di akhir, pembeli kembali ke toko.
- **Pertanyaan penutup:** "kalau pelangganmu chat sekarang, siapa yang menjawab?"

| Detik | Isi dari live | Tempat |
|---|---|---|
| 0–5 | Masalah: chat lambat, pembeli pergi | plaza |
| 5–17 | 1ENGAGE x Meta membuka hackathon, 422 tim, misi membuat agen AI di WhatsApp | aula, plaza |
| 17–34 | 6 brand, proposal paling lambat 31 Des, belum perlu aplikasi, bentuknya dokumen bukan slide, masalah dibuktikan lewat wawancara, jangan serahkan semua ke AI | kelas |
| 34–43 | Nilai terbesar 20% untuk solusi, lalu seleksi 422 → 24 → 12 → 6 | balai kota |
| 43–49 | Hackathon Day 28–29 Jan | gym |
| 49–58 | Pembeli kembali, pertanyaan penutup | plaza sore hari |

| File | Isi |
|---|---|
| `prompt-antigravity-live-kickoff.txt` | **Wajib.** Aturan, naskah, 9 tokoh, set, 19 shot, cek kualitas, render |
| `naskah-live-kickoff.txt` | 13 kalimat, 135 kata. Dipakai hanya kalau suara dibuat sendiri |
| `brief-sutradara-live-kickoff.md` | Pegangan lengkap: visi, tokoh dan kode warna, daftar shot, **cek fakta per kalimat terhadap rekap**, prompt revisi, bahan unggah |

Semua angka dan tanggal di naskah saya cocokkan dengan [rekap.md](../rekap_live/rekap.md). Hadiah dan jadwal mentorship sengaja tidak dimasukkan supaya durasinya tetap 1 menit.

- **Belum dicoba dirender.** Skill ini menyarankan naskah 20–45 detik, sedangkan naskah ini sekitar 60 detik. Kalau render gagal, pecah menjadi dua video: kalimat 1–6 dan kalimat 7–13.
- "1ENGAGE" saya tulis "One Engage" supaya suara AI tidak membacanya "satu engage".
- Sebelum diunggah ke publik, cek dulu aturan panitia soal membagikan materi kick-off.

Skill: cara-berpikir-claude, karpathy-guidelines


### Renaldy, 15.29

https://github.com/raenaldiardiansyah/ai-roblox.git

masukkan ke sini sja skealian dengan transcript dan sourcenya semua


### Claude, 15.29

- _Langkah: Check GitHub repo visibility, auth, and source file sizes_
- _Langkah: Clone the GitHub repo and inspect its contents and git identity_
- _Langkah: Clone the GitHub repo and inspect its contents and git identity_
- _Langkah: Copy video briefs, recap, and transcript into the repo clone and write a README_
- _Langkah: Commit the files and push to the GitHub repo_
- _Langkah: Commit the files and push to the GitHub repo_
- _Langkah: Re-clone the repo anonymously to verify the pushed files_
- _Langkah: Re-clone the repo anonymously to verify the pushed files_

Sudah masuk dan terverifikasi. Semua file sekarang ada di https://github.com/raenaldiardiansyah/ai-roblox (commit `c72413f`, atas nama Anda, tanpa atribusi AI).

| Folder | File |
|---|---|
| `/` | `README.md`: isi repo, cara pakai, dan **daftar semua sumber** (live kick-off di YouTube, 3 video referensi, repo skill `enraidev`) |
| `video_animasi/` | Brief, prompt, dan naskah untuk 2 video ("bohong membeku" dan ringkasan live kick-off) |
| `rekap_live/` | `rekap.md` dan `transkrip_otomatis.txt` |

Saya cek dengan meng-clone ulang tanpa login, dan 9 file masuk semua. Karena bisa di-clone tanpa login, **repo ini publik**. Siapa pun bisa membaca transkrip dan rekapnya.

Yang sengaja **tidak** saya masukkan:
- **Rekaman audio live** (55 MB).
- **Gambar slide kick-off.**
- **12 foto slide mentoring Meta 16 Des.** Foto ini berasal dari sesi khusus peserta, jadi paling riskan kalau dipublikasikan.

Semua itu materi milik panitia dan Meta. Akibatnya, gambar di `rekap.md` tidak tampil di GitHub. README sudah menjelaskan hal ini dan memberi link rekaman live di YouTube.

Clone lokalnya ada di folder scratchpad dan bisa terhapus. Salinan yang aman ada di GitHub.

Mau saya masukkan juga audio dan gambar slide-nya ke repo publik itu?

Skill: cara-berpikir-claude, karpathy-guidelines


### Renaldy, 15.33

<pasted_content id="96ae">
🎨 5 Style Animasi yang Tersedia di Plugin Ini:
• /roblox3d — Animasi Roblox 3D cepat (Three.js)
• /roblox-story — Cerita kota Roblox 3D + lip-sync
• /vintage2d — Kartun 2D vintage di dunia 3D
• /vox-collage — Explainer gaya kolase kertas Vox
• /vox-dossier — Gaya dokumenter arsip gelap
</pasted_content id="96ae">

ini sudah ada ?


### Claude, 15.33

Kelima gaya itu sudah ada di dalam skill. Semuanya ikut terpasang sekali jalan saat teman Anda menjalankan "Tolong install skill GitHub ini…".

Di brief dan repo `ai-roblox`, kami **hanya memakai `/roblox3d`**. Empat gaya lain tidak disebut sama sekali.

| Gaya | Status di brief kita | Catatan |
|---|---|---|
| `/roblox3d` | **Dipakai** di kedua video | Hanya gaya ini yang dokumentasinya (SKILL.md) sudah saya baca, jadi nama set, tokoh, gerakan, dan SFX di prompt pasti cocok |
| `/roblox-story` | Belum | Kota 3D bertekstur dengan lip-sync. Set-nya berbeda (`townStreet`, `tabletPlaza`, `volcano`), jadi prompt kita tidak bisa dipakai apa adanya |
| `/vintage2d` | Belum | Kartun 2D, bukan karakter balok |
| `/vox-collage` | Belum | Explainer kolase kertas, cocok untuk materi kick-off yang penuh angka |
| `/vox-dossier` | Belum | Dokumenter gelap. Kurang cocok untuk nada video kita |

Kalau mau memakai gaya lain, saya perlu membaca SKILL.md gaya itu dulu, lalu menulis ulang prompt-nya. Prompt yang sekarang memakai kosakata khusus `/roblox3d`.

Mau saya tambahkan daftar 5 gaya ini ke README dan brief, atau sekalian membuat versi `/vox-collage` untuk video kick-off?

Skill: cara-berpikir-claude


### Renaldy, 15.33

<pasted_content id="96ae">
/roblox-story	Belum	Kota 3D bertekstur dengan lip-sync. Set-nya berbeda (townStreet, tabletPlaza, volcano), jadi prompt kita tidak bisa dipakai apa adanya
/vintage2d	Belum	Kartun 2D, bukan karakter balok
/vox-collage	Belum	Explainer kolase kertas, cocok untuk materi kick-off yang penuh angka
/vox-dossier	Belum	Dokumenter gelap. Kurang cocok untuk nada video kita

Kalau mau memakai gaya lain, saya perlu membaca SKILL.md gaya itu dulu, lalu menulis ulang
</pasted_content id="96ae">

kenaopa ga kamu pake ?


### Claude, 15.33

Saya tidak memakainya karena tiga alasan:

1. **Anda minta "video Roblox".** Format "Di kota ini…" di video referensi 2 dan 3 memang dibuat dengan `/roblox3d`. Gaya lain tidak berbentuk karakter balok (`/vintage2d`, `/vox-collage`, `/vox-dossier`), atau tokoh dan set-nya berbeda (`/roblox-story`).
2. **Satu video hanya bisa memakai satu gaya.** Skill merender satu gaya per perintah, jadi lima gaya tidak bisa digabung dalam satu video.
3. **Saya hanya membaca SKILL.md milik `/roblox3d`.** Supaya prompt pasti jalan, semua nama set, tokoh, gerakan, dan SFX saya ambil dari dokumen itu. Kalau saya menulis prompt untuk gaya lain tanpa membaca dokumennya, saya hanya menebak, dan Antigravity bisa salah atau gagal.

Kekurangan saya: `/roblox-story` sebenarnya juga cocok karena masih karakter balok dan punya **lip-sync** (mulut tokoh bergerak saat bicara), dan itu tidak saya bandingkan. Untuk video kick-off yang penuh angka, `/vox-collage` mungkin juga lebih jelas.

Mau saya baca SKILL.md `/roblox-story` dan `/vox-collage`, lalu buatkan versi video kick-off untuk kedua gaya itu supaya teman Anda bisa membandingkan?

Skill: cara-berpikir-claude


### Renaldy, 15.34

intage ga usah roblox story juga dimasukkan ? supaya bisa mendudukung atau ga perlu ?


### Claude, 15.35

Vintage memang tidak perlu. **`/roblox-story` perlu dimasukkan sebagai versi alternatif untuk video kick-off.** Saya baru membaca SKILL.md-nya, dan ternyata gaya ini lebih cocok untuk video 1 menit:

| | `/roblox3d` (dipakai sekarang) | `/roblox-story` |
|---|---|---|
| Durasi yang dirancang | Naskah 20–45 detik | **Cerita 1–2 menit** |
| Wajah tokoh | Ekspresi | **Mulut bergerak mengikuti suara (lip-sync), berkedip, melirik** |
| Set | plaza, classroom, gym, schoolyard, townhall, auditorium | townStreet, tabletPlaza, courtyard, kitchen, nightField, volcano |
| Caption | Kata kunci kuning | Satu kata per tampilan |
| Render | Cepat (Three.js + Chrome) | Lebih berat dan lambat (Remotion, 1 proses) |

Pembagiannya jadi begini:
- **Video "bohong membeku" (30 detik):** tetap `/roblox3d`. Ceritanya butuh kelas, dan gaya ini cepat.
- **Video kick-off (60 detik):** tambahkan versi `/roblox-story`. Durasinya pas dengan rancangan gaya ini, dan lip-sync membuat tokoh terlihat benar-benar bicara.

Konsekuensinya, gaya ini tidak punya kelas, aula, atau balai kota, jadi adegan harus dipindah. Misalnya kick-off di `courtyard`, mentoring di `tabletPlaza`, dan toko Pak Budi di `townStreet`. Nama gerakan dan kameranya juga berbeda. Detailnya ada di `engines/roblox-story/references/catalogue.md` dan `story-format.md`, yang belum saya baca.

Mau saya baca dua file referensi itu lalu membuat versi `/roblox-story` untuk video kick-off, lalu memasukkannya ke repo `ai-roblox`?

Skill: cara-berpikir-claude


### Renaldy, 15.35

<pasted_content id="96ae">
A. Temuan Teknis dari Kode Engine /roblox3d (yang perlu disesuaikan)
Bug highlight kuning *multi-kata* di engine (studio.js)
Engine mengecek sorotan kuning per 1 kata (^\*.*\*$). Jadi di naskah kick-off: *422 tim*, *kembali lagi*, *Hackathon Day* (dan di naskah bohong-membeku: *diam di tempat*) tidak akan menyala kuning kecuali ditulis per kata (*422* *tim*, *kembali* *lagi*, *Hackathon* *Day*).
Selain itu, intake_tts.py menimpa ulang script.txt tanpa tanda * setelah generate Edge TTS—ini perlu kita jaga/pulihkan supaya highlight kuning tidak hilang semua.
Teks bawaan set 3D bisa "bocor" ke video (sets.js)
classroom punya papan tulis default MATH TEST / 7 x 8 = ? (bisa diganti lewat s.board(...)).
townhall punya podium default NO CLAPPING (bisa diganti lewat s.podium(...)).
auditorium punya banner panggung permanen SPELLING BEE dan gym punya banner DODGEBALL CHAMPIONSHIP (di luar helper bawaan, tapi bisa kita hindari lewat framing kamera atau kita patch kecil di engine proyek ini supaya teksnya relevan, misal "MARTECH HACKATHON" & "HACKATHON DAY").
Kabar baiknya: di brief tertulis papan toko sign mungkin tidak bisa diberi teks—ternyata di props.js, K.prop('sign', 'TOKO PAK BUDI') bisa diberi tulisan custom!
Teks s.stamp dan s.title kepanjangan bisa terpotong layar 9:16
stamp (~119px) mendukung multi-baris (\n), sedangkan title (~76px) cuma 1 baris tanpa auto-wrap.
Teks seperti "CHAT TIDAK DIBALAS", "AGEN AI DI WHATSAPP", "HACKATHON DAY 28-29 JAN", dan "SIAPA YANG MENJAWAB?" berisiko keluar margin samping kalau dibiarkan 1 baris ukuran default. Perlu dipersingkat / dipecah 2 baris / diperkecil size-nya.
Musik latar (BGM) sebenarnya BISA langsung di-mix oleh engine (mix.mjs)
Di brief tertulis /roblox3d tidak punya musik latar dan harus tambah di CapCut. Ternyata mix.mjs sudah punya fitur auto-ducking (sidechain) BGM di bawah suara narator jika diberi file audio di folder music/.
Detail set & timing shot
Set gym (Shot 17) aslinya lapangan kosong + tribun, tidak ada meja untuk menaruh trophy (alternatif: piala dipegang Raka pakai gesture trophy, atau kita tambahkan blok meja sederhana).
Shot 16 ("Lalu 12, lalu 6.") cuma 4 kata, berisiko lebih pendek dari batas QA engine (1,5 detik). Bisa diatasi dengan { quick: true } (min 0,9 detik) atau digabung transisi kamera dinamis dengan Shot 15.
s.crowd("pembeli") / s.crowd("peserta") di engine hanya membaca nama kursi/spot bawaan (row0..row27 di auditorium, row0..row14 di townhall, desk0..desk5 di classroom), bukan nama bebas—ini nanti saya sesuaikan otomatis di shots.js.
B. Pertanyaan yang Perlu Kamu Jawab Sebelum Mulai Dibuat

Cukup balas pakai nomornya saja bro:

Video mana yang mau dibuat sekarang?

Opsi 1: Video Kick-off Martech Hackathon (~60 detik) — "Di Kota Ini, Chat yang Lambat Ditinggal Pelanggan"
Opsi 2: Video Bohong Bikin Membeku (~30 detik)
Opsi 3: Keduanya (sebutkan mana dulu).
(Tambahan kalau pilih Video 1): Di rekap.md tim kamu ambil use case MyRepublic. Video ini tetap mau umum membahas 6 brand sesuai naskah-live-kickoff.txt, atau mau disinggung/fokus ke MyRepublic?

Cek tanggal & isi naskah Kick-off (kalau pilih Video 1):

Di naskah tertulis "Fase satu: pilih use case, lalu kirim proposal paling lambat 31 Desember." (padahal di rekap.md, batas pilih use case 16 Des).
Mau persis kata per kata seperti naskah-live-kickoff.txt (sebagai rekap live 14 Des), atau mau direvisi kalimatnya?

Suara narator & kecepatan:

Pakai Edge TTS otomatis: id-ID-ArdiNeural (cowok) atau id-ID-GadisNeural (cewek), atau kamu mau kirim file rekaman suara sendiri?
Untuk gaya trailer 60 detik, oke kalau tempo TTS dinaikkan sedikit (misal +10%) biar lebih nge-beat dan durasi pas di 55–60 detik?

Banner & properti teks di 3D:

Boleh saya sesuaikan semua teks di set (papan toko "TOKO PAK BUDI", papan tulis "FASE 1: PROPOSAL\n31 DESEMBER", podium "SELEKSI JURI", plus patch banner "SPELLING BEE" / "DODGEBALL" jadi "MARTECH HACKATHON" / "HACKATHON DAY")?
Untuk stamp/title yang panjang, oke saya pecah 2 baris / persingkat sedikit biar tidak terpotong layar HP?

Musik latar (BGM) & piala di Shot 17:

BGM mau kosong (nanti kamu tambah sendiri di CapCut/TikTok), atau kamu punya file BGM / mau dibuatkan BGM ringan langsung masuk ke render?
Di Shot 17 (gym), piala (trophy) mau dipegang Raka sambil selebrasi atau ditaruh di meja tambahan?

Langsung render atau sampai persiapan + preview QA dulu?

Mau langsung saya kerjakan sampai contact.jpg (preview QA) dulu untuk kamu cek visualnya, atau langsung full sampai out/tiktok_final.mp4?
</pasted_content id="96ae">

ini gmna ?


### Claude, 15.35

Itu pertanyaan dari Antigravity milik teman Anda. Ia membaca kode engine `/roblox3d` dan menemukan beberapa hal yang tidak tertulis di SKILL.md. Temuannya benar, dan sebagian berarti brief saya keliru:

- Musik latar ternyata **bisa** dicampur langsung lewat `mix.mjs`.
- Papan toko **bisa** diberi tulisan.
- Sorotan kuning hanya bekerja **per satu kata**.

Ini jawaban saya sebagai sutradara. Teman Anda cukup menyalinnya ke Antigravity:

```text
Jawaban:

1. Opsi 3: Video 1 (Kick-off) dulu, Video 2 (Bohong Membeku) sesudahnya.
   Video 1 tetap umum membahas 6 brand sesuai naskah, karena ini rekap live 14 Des. Jangan fokus ke MyRepublic.

2. Naskah boleh direvisi di dua hal ini saja, sisanya tetap persis kata per kata:
   a. Kalimat ke-7 ganti jadi:
      Fase satu: pilih use case sampai 16 Desember, lalu kirim *proposal* paling lambat 31 Desember.
   b. Sorotan kuning dibuat per kata: *422* *tim*, *kembali* *lagi*, *Hackathon* *Day*.
   Setelah intake_tts.py jalan, pulihkan tanda * di script.txt supaya sorotan kuning tidak hilang.

3. Suara: Edge TTS id-ID-ArdiNeural, tempo +10%. Target durasi 55-60 detik.

4. Ya, sesuaikan semua teks di set:
   - sign: "TOKO PAK BUDI"
   - papan tulis (s.board): "FASE 1: PROPOSAL\n31 DESEMBER"
   - podium (s.podium): "SELEKSI JURI"
   - patch banner di salinan engine proyek ini: SPELLING BEE -> "MARTECH HACKATHON", DODGEBALL CHAMPIONSHIP -> "HACKATHON DAY"
   Teks panjang dipecah 2 baris memakai s.stamp:
   - "CHAT TIDAK\nDIBALAS"
   - "AGEN AI\nDI WHATSAPP"
   - "HACKATHON DAY\n28-29 JAN"
   - "SIAPA YANG\nMENJAWAB?"
   Teks pendek (422 TIM, 6 BRAND NYATA, SOLUSI 20%, 24, 12, 6, 31 DESEMBER) boleh tetap. Kalau masih terpotong di 9:16, kecilkan ukurannya.

5. BGM dikosongkan dulu. Kalau nanti saya kirim file musik, taruh di folder music/ dan pakai auto-ducking dari mix.mjs.
   Shot 17: piala dipegang Raka dengan gesture trophy, tanpa meja tambahan.
   Shot 15 dan 16 digabung jadi satu shot dengan stempel 24, 12, 6 muncul berurutan, supaya tidak ada shot di bawah 1,5 detik.
   s.crowd silakan disesuaikan ke nama kursi/spot bawaan engine.

6. Kerjakan sampai preview QA (contact.jpg) dulu. Tunjukkan ke saya sebelum render final.
```

Penjelasan singkat:

- **Video 1 dulu**, karena itu yang terakhir Anda minta. Video ini juga rekap untuk semua peserta, jadi tetap membahas 6 brand.
- **Kalimat ke-7 direvisi** karena kalimat lama terbaca seolah use case juga dipilih sampai 31 Des. Di rekap, batas pilih use case adalah 16 Des, sedangkan 31 Des adalah batas proposal.
- **Musik dikosongkan** karena belum ada file musik bebas hak cipta. Kalau nanti ada, cukup taruh di folder `music/` dan engine menurunkan volumenya otomatis di bawah suara narator.
- **Preview dulu** supaya Anda melihat hasil visualnya sebelum menunggu render penuh.

File brief, prompt, dan naskah di repo `ai-roblox` masih memuat kesalahan tadi: sorotan multi-kata, klaim "tidak ada musik", stempel yang terlalu panjang, dan kalimat ke-7.

Mau saya perbaiki ketiga file itu di repo sesuai jawaban ini?

Skill: cara-berpikir-claude


### Renaldy, 15.37

perbaiki dan push kalo gitu?


### Claude, 15.39

- _Langkah: Regenerate the kick-off script and Antigravity prompt with the fixes_

File kick-off sudah beres. Sekarang saya perbaiki file video "bohong membeku" dengan masalah yang sama: sorotan multi-kata, papan tulis "MATH TEST", dan klaim soal musik.

- _Langkah: Locate lines in the first brief that need fixing_
- _Langkah: Regenerate the first video's prompt and script, then check for remaining multi-word highlights_
- _Langkah: Check every highlighted token opens and closes with an asterisk_

Semua token sorotan sudah valid per kata. Sekarang saya salin ke repo, lalu commit dan push.

- _Langkah: Copy updated files into the repo clone and stage them_
- _Langkah: Commit the fixes and push to GitHub_
- _Langkah: Commit the fixes and push to GitHub_
- _Langkah: Pull the published repo and confirm the fixes are live_

Sudah saya perbaiki dan push ke GitHub (commit `935a52f`). Sebelum mengubah apa pun, saya cek ulang semua temuan teman Anda langsung di kode engine, dan semuanya benar.

**Video kick-off** (`naskah-`, `prompt-`, `brief-…-live-kickoff`):
- **Sorotan kuning:** frasa sekarang ditulis per kata, yaitu `*422* *tim*`, `*kembali* *lagi*`, dan `*Hackathon* *Day*`. Ada juga aturan untuk mengembalikan tanda `*` setelah `intake_tts.py` menghapusnya.
- **Kalimat ke-7:** "pilih use case sampai 16 Desember, lalu kirim proposal paling lambat 31 Desember".
- **Teks bawaan set:** diganti menjadi `TOKO PAK BUDI`, `FASE 1: PROPOSAL / 31 DESEMBER`, `SELEKSI JURI`, dan banner `MARTECH HACKATHON` / `HACKATHON DAY`.
- **Stempel panjang:** dipecah jadi 2 baris. `s.title` hanya dipakai untuk teks pendek.
- **Shot:** shot 15 dan 16 digabung, jadi sekarang 18 shot. Piala dipegang Raka.
- **Suara:** ArdiNeural dengan tempo +10%, tanpa musik dulu. Folder `music/` disiapkan kalau nanti mau menambah musik.
- **Alur kerja:** Antigravity berhenti di preview `contact.jpg` dan menunggu persetujuan sebelum render final.
- **Catatan engine (Bagian 12 brief):** tabel bukti dari kode untuk setiap temuan.

**Video bohong membeku:**
- Sorotan `*diam* *di* *tempat*` per kata, dengan aturan yang sama untuk mengembalikan tanda `*`.
- Papan tulis diganti `s.board('PR HARI INI')` supaya tulisan "MATH TEST" tidak muncul.
- Keterangan "tidak ada musik" yang keliru sudah saya ganti dengan cara memakai folder `music/`.
- `s.crowd` sekarang memakai kursi bawaan `desk0`..`desk5`.

Saya sudah memastikan semua kata yang disorot memakai tanda `*` per kata, dan perubahannya sudah ada di GitHub.

Prompt kick-off yang baru berisi jawaban yang sama dengan yang saya susun tadi. Kalau teman Anda sudah menempelkan jawaban itu ke Antigravity, ia tidak perlu menempel prompt baru.

Skill: cara-berpikir-claude, karpathy-guidelines


### Renaldy, 15.44

<pasted_content id="96ae">
Di repo ai-roblox ada dua brief video. Video mana yang mau dikerjakan?

1/2

(Recommended) Live kick-off Martech Hackathon (~60 detik, berhenti di preview contact.jpg)

Bohong membeku (~30 detik, langsung render sampai tiktok_final.mp4)

Keduanya (mulai dari Live kick-off dulu)
</pasted_content id="96ae">


### Claude, 15.44

Pilih **"Keduanya (mulai dari Live kick-off dulu)"**. Ini sama dengan jawaban sebelumnya (Opsi 3: Video 1 dulu, lalu Video 2).

Kalau teman Anda bisa menambah catatan, tulis ini:

```text
Keduanya. Mulai dari Live kick-off, berhenti di preview contact.jpg dan tunggu persetujuan saya. Setelah kick-off disetujui dan dirender final, kerjakan Bohong membeku.
```

Alasan urutannya: kick-off lebih panjang dan lebih berisiko, jadi masalahnya ketahuan lebih dulu, misalnya teks bawaan set, stempel, atau sorotan kata. Perbaikan yang sama nanti ikut terbawa ke video "Bohong membeku", yang langsung dirender sampai `tiktok_final.mp4`.

Skill: cara-berpikir-claude


### Renaldy, 15.44

<pasted_content id="96ae">
Skill /roblox3d (enraidev/roblox-animation-free-skill) belum terpasang. Boleh saya install?

2/2

(Recommended) Ya, periksa kodenya lalu install skill & dependensi (npm/pip)

Tidak usah install global, jalankan secara lokal di folder scratch saja
</pasted_content id="96ae">


### Claude, 15.44

Pilih **opsi 1: "Ya, periksa kodenya lalu install"**, dengan satu tambahan supaya komputer teman Anda tetap bersih:

```text
Ya. Periksa kodenya dulu dan laporkan kalau ada yang mencurigakan: perintah yang mengirim data keluar, menghapus file di luar folder proyek, atau mengunduh program lain. Lalu install skill-nya. Paket Python (numpy, faster-whisper, edge-tts, pillow, scipy) dipasang di virtual environment (venv) khusus proyek ini, jangan di Python global.
```

Alasannya:
- **Opsi 1 dipilih** karena perintah `/roblox3d` di prompt hanya dikenali kalau skill-nya benar-benar terpasang. Kalau dijalankan lepas di folder scratch, agen harus menjalankan skrip secara manual dan lebih mudah salah langkah.
- **Kodenya diperiksa dulu** karena ini kode pihak ketiga yang akan menjalankan `npm install` dan `pip install` di komputer teman Anda.
- **Pakai venv** supaya paket Python tidak bercampur dengan Python utama dan mudah dihapus nanti.

Yang menyetujui tetap teman Anda, karena skill ini dipasang di komputernya.

Skill: cara-berpikir-claude


### Renaldy, 16.15

kamu tau susara pitch tinggi yg viral di tiktok ga ?


### Claude, 16.15

Tahu. Yang dimaksud suara narator cempreng bernada tinggi di video "In this town…" yang viral. **Skill `/roblox3d` sudah punya alat untuk membuatnya**, yaitu `engines/roblox3d/engine/tools/kidify.py`. Menurut keterangan di kodenya, alat ini menaikkan nada suara tanpa mengubah kecepatan bicara, supaya terdengar seperti narator video "In this town".

| Pengaturan | Hasil |
|---|---|
| `--pitch 1.30` (bawaan) | Sedikit cempreng, sekitar 276 Hz. Disetel untuk suara ElevenLabs "Mimi", narator bawaan kit ini |
| `--pitch 1.45` | Lebih cempreng, sekitar 308 Hz |

Karena kecepatannya tidak berubah, waktu tiap kata tetap sama, sehingga caption dan shot tetap sinkron.

Saran saya pakai suara **perempuan `id-ID-GadisNeural`** sebagai dasar. Suara laki-laki (Ardi) yang dinaikkan nadanya cenderung terdengar aneh, bukan lucu. Kalimat tambahan untuk teman Anda di Antigravity:

```text
Suara narator dibuat gaya "in this town" yang cempreng:
1. Buat TTS dengan edge-tts --voice id-ID-GadisNeural --rate=+10% dari naskah, simpan sebagai suara.mp3.
2. Naikkan nadanya: python "<PLUGIN_ROOT>/engines/roblox3d/engine/tools/kidify.py" suara.mp3 suara_kid.mp3 --pitch 1.30
3. Intake memakai --audio suara_kid.mp3 dan --script naskah (lalu pulihkan tanda * di script.txt).
Buat juga versi --pitch 1.45 untuk perbandingan, dan tunjukkan dua-duanya sebelum lanjut.
```

Saya belum mendengar hasilnya. Mana yang lebih enak, 1.30 atau 1.45, sebaiknya dipilih setelah teman Anda mendengar kedua versi.

Mau saya masukkan pengaturan suara ini ke brief dan prompt di repo `ai-roblox`?

Skill: cara-berpikir-claude


## 23-12-2026


### Renaldy, 16.30

Nanti saja


### Claude, 16.30

Oke, repo tidak saya ubah. Pengaturan suara cempreng tadi tetap bisa dipakai kapan saja dengan menempelkan teksnya langsung ke Antigravity.


### Renaldy, 16.36

<pasted_content id="96ae">
*8-10 halaman*

- ⁠executive summary: 1 page
- ⁠prob statement & mar: 2 page
- ⁠strategic solution: 1 page
- ⁠target persona & user journey blueprint: 1 page
- ⁠technical feasibility & ecosystem: 2 page
- ⁠go to market & cust journey: 1 page
- ⁠business impact: 1 page
/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEABsbGxscGx4hIR4qLSgtKj04MzM4PV1CR0JHQl2NWGdYWGdYjX2Xe3N7l33gsJycsOD/2c7Z//////////////8BGxsbGxwbHiEhHiotKC0qPTgzMzg9XUJHQkdCXY1YZ1hYZ1iNfZd7c3uXfeCwnJyw4P/Zztn////////////////CABEIAEgAHwMBIgACEQEDEQH/xAAuAAACAwEAAAAAAAAAAAAAAAAAAQIDBQQBAQEBAQAAAAAAAAAAAAAAAAABAwL/2gAMAwEAAhADEAAAAMAapqIlnbx6MvJzak7xi9NelpKszW4UqdhnrTJxS2AEWB//xAAhEAACAgICAwADAAAAAAAAAAABAgARAwQSMSEiMkJTgf/aAAgBAQABPwA2tiAA9mp8gixOV9wZC34iFh2VgBIuMGXsTXxJk58j0INPAR4ckzYwYMSEoxMXDlymkBYTVyKha1uJtYv1CZReuzstKzeJr7+HEipQEq/kGa+uzsJuuWC41BpYwNxWAmDYxBAOJUzY2cbH0Exoc2QJ1cWwPm5zcwkk3EyOjch3FaqoQGr9ISB2s/kLKFWmnLz2ahNky/Wrn//EABsRAAIBBQAAAAAAAAAAAAAAAAECABARICFB/9oACAECAQE/AKkGIAW3HtzH/8QAGxEAAgIDAQAAAAAAAAAAAAAAAQIAERAgIVH/2gAIAQMBAT8AyW8FxyQvIlgd1//Z
*8-10 halaman*

- ⁠executive summary: 1 page
- ⁠prob statement & mar:
- ⁠strategic solution:
- ⁠target persona & user journey blueprint:
- ⁠technical feasibility & ecosystem 
- ⁠go to market & cust journey:
- ⁠business impact: 1 page
Gangguan koneksi internet tidak hanya berdampak pada terhentinya layanan, tetapi juga dapat menimbulkan ketidakpastian bagi pelanggan mengenai penyebab gangguan, proses penanganan, dan estimasi waktu pemulihan. Sejumlah keluhan pelanggan MyRepublic yang dipublikasikan melalui Media Konsumen sepanjang 2025 menunjukkan beberapa permasalahan dalam proses penanganan gangguan. Salah satu pelanggan melaporkan bahwa gangguan internet berlangsung selama beberapa hari dan mengharuskannya melakukan tindak lanjut berulang kali karena belum memperoleh kepastian waktu perbaikan [1]. Keluhan lainnya menyebutkan bahwa pelanggan tidak menerima informasi lanjutan setelah laporan dibuat, bahkan terdapat kasus ketika status tiket dinyatakan selesai meskipun koneksi internet pelanggan masih belum berfungsi [2]. Selain itu, terdapat laporan gangguan yang dialami oleh beberapa pelanggan di wilayah yang sama, tetapi pelanggan masih menghadapi keterbatasan informasi mengenai perkembangan pemulihan jaringan [3]. 

Temuan tersebut memperlihatkan adanya peluang untuk meningkatkan transparansi komunikasi dan kesinambungan penanganan gangguan, terutama ketika pelanggan harus menunggu proses perbaikan teknis. Dalam kondisi tersebut, pelanggan berpotensi menghubungi layanan pelanggan berulang kali hanya untuk memperoleh informasi mengenai status laporan yang telah disampaikan. Situasi ini dapat menambah beban komunikasi bagi tim layanan pelanggan sekaligus memperpanjang ketidakpastian yang dirasakan pelanggan. Oleh karena itu, diperlukan pendekatan layanan yang tidak hanya menerima laporan gangguan, tetapi juga mampu mengidentifikasi keterkaitan laporan dengan insiden jaringan, memberikan panduan penanganan awal, serta menyampaikan perkembangan pemulihan secara proaktif. Pendekatan tersebut diharapkan dapat menciptakan proses pemulihan layanan yang lebih transparan, terkoordinasi, dan berorientasi pada kepastian bahwa koneksi pelanggan telah kembali berfungsi.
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
https://chatgpt.com/share/6b26ac4d-b55c-83ee-a10a-102d153d95ef
https://downdetector.id/en/status/myrepublic/
https://vt.tiktok.com/ZSGbBsc24/
https://downdetector.id/en/?utm_source=chatgpt.com
/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEABsbGxscGx4hIR4qLSgtKj04MzM4PV1CR0JHQl2NWGdYWGdYjX2Xe3N7l33gsJycsOD/2c7Z//////////////8BGxsbGxwbHiEhHiotKC0qPTgzMzg9XUJHQkdCXY1YZ1hYZ1iNfZd7c3uXfeCwnJyw4P/Zztn////////////////CABEIAEgAHwMBIgACEQEDEQH/xAAtAAADAQEBAAAAAAAAAAAAAAAABAUBAgMBAQEBAAAAAAAAAAAAAAAAAAABAv/aAAwDAQACEAMQAAAA8S2EQstC8nfDOn6khoWVUFr7LYIzKuXLOLadAWHIH//EACIQAAIDAAEEAwEBAAAAAAAAAAECAAMREgQFIUEVMVIiI//aAAgBAQABPwBe2JPiq58bWIe2KRMzPHicgQMXfMI9lIijjuSxxShLQdX1DOeJAiv1Bxi/gQOCgIncrCbVQSrBhBOw2lDwPudOxNeH0Z1PAWc/ZnNOYwQGqwgsPIhLgf5kARrzY4LZkVjpMNzgaZXdtba00+PMrY+zLCSd5Su9lRxmiAkAYItjqfqO7P8AYlYBBDMRAyYP7nNf1OS/qMy+mn//xAAXEQEBAQEAAAAAAAAAAAAAAAABEAAg/9oACAECAQE/AI4Yc//EABgRAAMBAQAAAAAAAAAAAAAAAAABAhAg/9oACAEDAQE/AMlFIllPn//Z
https://mediakonsumen.com/2025/06/12/tanggapan/tanggapan-perihal-perbaikan-gangguan-internet-myrepublic-memakan-waktu-berhari-hari-dan-sangat-tidak-jelas?utm_source=chatgpt.com
https://mediakonsumen.com/2025/07/01/tanggapan/tanggapan-perihal-baru-pasang-internet-myrepublicid-lalu-total-8-hari-internet-mati?utm_source=chatgpt.com
https://mediakonsumen.com/2025/04/28/surat-pembaca/pelayanan-perbaikan-gangguan-internet-myrepublic-memakan-waktu-berhari-hari?utm_source=chatgpt.com
https://mediakonsumen.com/2025/04/25/surat-pembaca/layanan-perbaikan-myrepublic-memakan-waktu-dan-tidak-kunjung-selesai?utm_source=chatgpt.com
/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEABsbGxscGx4hIR4qLSgtKj04MzM4PV1CR0JHQl2NWGdYWGdYjX2Xe3N7l33gsJycsOD/2c7Z//////////////8BGxsbGxwbHiEhHiotKC0qPTgzMzg9XUJHQkdCXY1YZ1hYZ1iNfZd7c3uXfeCwnJyw4P/Zztn////////////////CABEIAEgAHwMBIgACEQEDEQH/xAAwAAACAwEBAAAAAAAAAAAAAAAAAQIDBQQGAQADAQEAAAAAAAAAAAAAAAAAAQIDBP/aAAwDAQACEAMQAAAAyDZu2fnj0bGzXgzLNZhWrZYTXbFhF5i5dtM4W1NhSfGFH//EACoQAAIBAwEFCAMAAAAAAAAAAAABAgMREgQVITFBkQUTFDJCQ1FSU2OB/9oACAEBAAE/AFSqcHF9Dw8uSY6NSO5Qb/g6dX6PoPWQlLyFPXU6asoI2jCXtxPHwXoQ+x1+Q2KvubGS9wfY37C7yM06iHFymnvJxbQ6iTaHUiuCVyNTLyiJQtLdEdKC5GCXIi5cGrC1UEhaiNjv4xFqYJCzsJTOo3ZWMZv0mEvgwl8Do18299j/xAAeEQABBAIDAQAAAAAAAAAAAAAAAQIDExRSEDFhUf/aAAgBAgEBPwBYZE7Qok1MiXcyJd+bn+Fz/Chv1RsaNP/EABoRAAIDAQEAAAAAAAAAAAAAAAABAhJRExD/2gAIAQMBAT8Aoykiz0s99pEojo8Ojw//2Q==
/9j/4AAQSkZJRgABAQAAAQABAAD/2wCEABsbGxscGx4hIR4qLSgtKj04MzM4PV1CR0JHQl2NWGdYWGdYjX2Xe3N7l33gsJycsOD/2c7Z//////////////8BGxsbGxwbHiEhHiotKC0qPTgzMzg9XUJHQkdCXY1YZ1hYZ1iNfZd7c3uXfeCwnJyw4P/Zztn////////////////CABEIAEgAHwMBIgACEQEDEQH/xAAtAAADAQEAAAAAAAAAAAAAAAAAAgMBBAEBAQEBAAAAAAAAAAAAAAAAAQIAA//aAAwDAQACEAMQAAAA4Z2auajyic19uoL0zkzWamC9EwV2dedbzxYAswNv/8QAJBAAAQQBAwQDAQAAAAAAAAAAAQACAxEEEiExExQiU0NRUmH/2gAIAQEAAT8AbjxEVZRxmXsVFBBRDyVNDAOCVE46OEGhMe1jzsp3h6jLwwUNkXPW6fdKF1MCcL5KiLA/y4U5ab08KOSmAUi8k3StPOyirphH+UmhlnUVLprZRtkLRS0S/S8k66UVhgoq3fpatypSCEMTMArpFdrl+ortMv1FHDyz8RX/xAAcEQABBAMBAAAAAAAAAAAAAAARABASMQECISL/2gAIAQIBAT8AR2mI8FtL1EZq2PQ5RX//xAAcEQABAwUAAAAAAAAAAAAAAAAAERIhARAgMlH/2gAIAQMBAT8AnpK7VwW7Rp//2Q==
[tautan OneDrive tim, minta ke Renaldy] *BUSINESS PROPOSAL*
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
https://www.myrepublic.co.id/?utm_source=morarepublic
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
***Buat agentic yang bisa reminder costumer/client***
***Buat supaya bisa menerima berbagai macam variant pertanyaan, kalau sudah sangat dalam nanti bisa diarahin ke human agent***
***yang belum ada di wa, belum ada fitur native payment***
Permasalahan yang dialami pelanggan (customer) penyedia layanan internet (ISP) atau Network Access Provider (NAP) terbagi ke dalam beberapa kategori utama, mulai dari gangguan teknis jaringan hingga layanan operasional:

1. Gangguan Konektivitas & Fisik (Layer 1 – Layer 2)
Putusnya Kabel Fiber Optic (FO Cut): Terjadi akibat pekerjaan galian utilitas jalan, tiang tumbang, terbakar, atau gigitan hewan pengerat pada jalur distribusi maupun dropcore ke lokasi pelanggan.

Redaman Tinggi (High Attenuation / LOS): Sambungan splicing yang kurang sempurna, konektor kotor/longgar di ODP/ODC atau roset, serta kabel patchcord yang tertekuk (bending) menyebabkan lampu indikator LOS menyala merah atau koneksi putus-nyambung (flapping).

Gangguan Perangkat CPE/ONT: Modem/ONT atau router pelanggan hang, overheat, adaptor rusak, atau port LAN mengalami degradasi (negotiation turun dari 1 Gbps menjadi 100 Mbps).

Interferensi Wi-Fi Lokal: Pada pelanggan broadband/SOHO, keluhan "internet lambat" sering kali dipicu oleh penumpukan kanal (channel congestion) pada frekuensi 2.4 GHz atau jangkauan sinyal terhalang dinding tebal, bukan dari jalur utama ISP.

2. Kualitas Layanan & Performa Jaringan (Layer 3 – Layer 4)
Latency Tinggi & Jitter (Lag): Jalur routing memutar (sub-optimal routing), antrean trafik penuh (bufferbloat), atau gangguan pada kabel bawah laut internasional (submarine cable fault) yang membuat akses ke server luar negeri (misalnya Singapura, AS, Eropa) melambat atau packet loss saat bermain game/video conference.

Saturasi Bandwidth (Congestion): Kapasitas link utama, OLT uplink, atau peering/IP Transit penuh pada jam sibuk (peak hours), menyebabkan throughput pelanggan jauh di bawah paket yang dijanjikan (SLA/CIR).

Masalah DNS & Resolusi Nama: Server DNS ISP lambat merespons atau mengalami timeout, membuat halaman web terasa lama terbuka meskipun hasil speedtest dan ping ke IP publik normal.

Keterbatasan IP Publik & CGNAT: Pelanggan enterprise atau pengguna CCTV/server lokal kesulitan melakukan port forwarding atau akses jarak jauh karena berada di balik Carrier-Grade NAT (CGNAT) atau masalah blacklisted IP akibat ulah pengguna lain di blok IP yang sama.

3. Keamanan & Stabilitas Trafik
Serangan DDoS & Trafik Anomali: Pelanggan segmen korporat/ISP kecil terkena serangan DDoS yang membanjiri link mereka, atau sebaliknya perangkat pelanggan terinfeksi malware/botnet sehingga memicu flood keluar dan diblokir otomatis oleh sistem keamanan upstream.

BGP Hijacking / Route Leak: Kesalahan konfigurasi routing pada pelanggan yang menggunakan BGP sendiri (corporate/downstream ISP) sehingga prefiks IP tidak ter-advertise dengan benar atau tidak bisa diakses dari jaringan tertentu.

4. Layanan Pelanggan, Billing & Administrasi
Waktu Pemulihan (MTTR) Lama: Kurangnya informasi transparan saat terjadi gangguan massal (mass outage), tiket keluhan lambat direspons NOC/Helpdesk, atau jadwal kunjungan teknisi lapangan yang mundur.

Ketidaksesuaian Tagihan & Administrasi: Penagihan tetap berjalan saat layanan sedang gangguan panjang (tidak ada pemotongan restitution/SLA kredit), pemblokiran otomatis (isolir) akibat keterlambatan sinkronisasi pembayaran, atau kesulitan proses upgrade/downgrade kapasitas.
berarti kita bikin agentic ibarat jadi sales
</pasted_content id="96ae">

kamu bisa rapikan link dan caption dan hasil saya diskusi ga ?


### Claude, 16.36

claude-mem sedang berhenti menyimpan catatan karena limit Claude 5 jam Anda sudah terpakai 85%, jadi hasil sesi ini belum tentu tercatat di sana.

Bisa. Saya cek dulu isi link dan gambarnya supaya keterangannya sesuai sumber. Dua perintah di bawah hanya membaca: mengambil gambar dari pesan Anda ke folder sementara, dan membuka link yang Anda kirim.

- _Langkah: Extract the pasted images from the user's message and build a contact sheet_
- _Langkah: Open each shared link and read its title and description_
- _Langkah: Extract the pasted images from the user's message and build a contact sheet_
- _Langkah: Read the four complaint articles and the TikTok caption in parallel_
- _Langkah: Read the MyRepublic use case and the proposal rules in the recap_
- _Langkah: Read payment slides in the recap, list existing docs, find the original complaint links and the TikTok caption_
- _Langkah: Read the two original complaints, match pasted slides to saved slides, and read the mentoring recap_
- _Langkah: Read existing project docs so the notes stay consistent with them_

Hampir semua bahan sudah terbaca. Tinggal tiga hal yang perlu dipastikan sebelum ditulis: klaim soal native payment WhatsApp, angka Komdigi, dan dua link yang tadi tertutup (OneDrive, Downdetector).

- _Langkah: Check the Komdigi ISP subscriber figure at its source_
- _Langkah: Save the 12 new images with clear names and check the slides against the saved ones_
- _Langkah: Save the original chat text with image filenames and collect every link used earlier_
- _Langkah: Fix the image labels, locate the META folder in Downloads, and list the project layout_

Di Downloads hanya ada satu folder yang cocok, `META AI`. Saya lihat isinya dulu.

- _Langkah: List the files in the META AI download folder and find duplicates_

Isinya 3 PDF yang baru diunduh hari ini. Saya baca supaya nama dan captionnya sesuai isi.

- _Langkah: Read the text of the three PDFs_
- _Langkah: Read labels of earlier links and the remaining parts of the PDFs_
- _Langkah: Gather the images, slides and PDF copies into one organised folder_

Semua salinan PDF cocok dengan aslinya. Tinggal membaca sisa jurnal untuk dijadikan sumber, lalu menulis catatan dan daftar link.

- _Langkah: Read the remaining pages of the journal and the sample proposal_
- _Langkah: Move the original chat text into the folder and check its image references_
- _Langkah: Check that every image, PDF and link is captioned and every link opens_

Semua bahan diskusi sudah tersimpan rapi di satu folder, [bahan_diskusi](bahan_diskusi/). Mulai dari [00-catatan-diskusi.md](bahan_diskusi/00-catatan-diskusi.md).

| Isi | Keterangan |
|---|---|
| `00-catatan-diskusi.md` | Ide solusi, jatah halaman, draf Problem Statement, Market Opportunity, ringkasan ChatGPT, masalah ISP, dan caption semua gambar |
| `01-daftar-link.md` | 29 link dengan caption, termasuk link lomba dan video dari obrolan sebelumnya |
| `02-chat-asli.txt` | Teks chat asli |
| `gambar/` | 24 gambar dalam 5 kelompok |
| `pdf/` | 3 PDF dari `Downloads/META AI`; file aslinya tetap di sana |

**Yang perlu diperhatikan tim:**
1. **Posisi agen sebagai sales berisiko keluar dari tantangan.** Tantangan MyRepublic adalah dukungan purnajual. Lebih aman sales jadi fitur tambahan.
2. **Jangan tulis "WhatsApp belum punya native payment".** Slide Movida dari Meta justru menampilkannya. Yang tidak saya temukan adalah peluncuran resminya di Indonesia.
3. **Dua link Media Konsumen (Juni dan Juli) adalah tanggapan MyRepublic, bukan keluhannya.** Link keluhan aslinya sudah saya tambahkan. Nomor sitasi [1]-[3] saya pasangkan dari isi artikel, jadi tolong dicek.
4. **TikTok di screenshot adalah keluhan untuk Jujungnet**, bukan MyRepublic.
5. **Jurnal Telkom Karawang bisa dikutip.** Isinya mendukung ide reminder: perbaikan terhambat karena pelanggan tidak di rumah saat teknisi datang.
6. **Dua PDF LaQris adalah proposal lomba lain.** Pakai hanya sebagai contoh susunan.

**Belum lengkap:**
- Slide 1 dari posting Instagram 1ENGAGE belum ada filenya.
- Isi `BUSINESS PROPOSAL.docx` di OneDrive tidak terbaca.
- Kedua link Downdetector belum saya buka, dan isi laporan World Bank belum saya cek.
- Artikel Bisnis.com menolak pengecekan otomatis, jadi buka manual sebelum dikutip.

Skill: cara-berpikir-claude, karpathy-guidelines


### Renaldy, 16.47

jadi sudah kamu simpan semua ?


### Claude, 16.47

Sudah, semua yang Anda kirim tersimpan di [bahan_diskusi](bahan_diskusi/): 24 gambar, 3 PDF dari `META AI`, teks chat asli, dan semua link.

Yang **belum** ada di folder:
- **Slide 1 posting Instagram 1ENGAGE.** Yang terkirim ke saya hanya slide 2, 3, dan 4.
- **Isi `BUSINESS PROPOSAL.docx`.** Baru link OneDrive-nya yang tersimpan. Kalau mau ikut disimpan, unduh filenya lalu taruh di folder itu.

Untuk halaman web dan video, yang tersimpan adalah link dan captionnya, bukan salinan isinya. Folder ini hanya ada di komputer Anda, belum di-push ke GitHub.

Skill: tidak ada


### Renaldy, 16.47

untuk link dan file gmna saa kriim banyak link


### Claude, 16.47

Semua link Anda sudah masuk ke [01-daftar-link.md](bahan_diskusi/01-daftar-link.md). Di chat diskusi ada 10 link, dan saya sudah mencocokkannya satu per satu; tidak ada yang tertinggal:

| Link yang Anda kirim | Jumlah | Bagian di daftar |
|---|---|---|
| Media Konsumen | 4 | 1. Bukti keluhan |
| TikTok | 1 | 1. Bukti keluhan |
| Downdetector | 2 | 2. Pemantauan gangguan |
| MyRepublic | 1 | 3. Perusahaan dan data pasar |
| OneDrive (proposal) | 1 | 5. Dokumen kerja tim |
| ChatGPT | 1 | 5. Dokumen kerja tim |

Totalnya jadi 29 karena saya menambahkan link sumber (keluhan asli, Komdigi, World Bank, pembayaran WhatsApp) serta link lomba dan video dari obrolan sebelumnya.

Untuk **file**, 3 PDF dari `META AI` sudah disalin ke [pdf](bahan_diskusi/pdf/) dan gambarnya ke [gambar](bahan_diskusi/gambar/).

Yang tersimpan dari link adalah **alamat dan captionnya**, bukan isi halamannya. Kalau halamannya dihapus pemiliknya, isinya ikut hilang. Ini paling penting untuk 4 halaman Media Konsumen dan 2 keluhan asli yang saya tambahkan, karena itu bukti di proposal.

Mau saya simpan juga salinan PDF dari 6 halaman Media Konsumen itu ke folder `bahan_diskusi/pdf`?

Skill: tidak ada


### Renaldy, 16.48

Simpan PDF-nya


### Claude, 16.48

Saya cetak 6 halaman itu ke PDF dengan browser tanpa tampilan, memakai profil sementara yang terpisah dari Chrome/Edge Anda.

- _Langkah: Print the six Media Konsumen pages to PDF and read the start of each_

Keenam PDF jadi. Saya cek apakah kalimat buktinya lengkap dan tampilannya tidak tertutup iklan.

- _Langkah: Check key sentences in each PDF and render the first pages_

Kalimat buktinya lengkap, tetapi banner situs menutupi beberapa baris di tiap halaman. Saya cetak ulang tanpa banner, dengan alamat sumber dan tanggal akses di bagian atas.

- _Langkah: Reprint the six pages without site banners and check the evidence sentences again_

Teksnya sekarang tidak tertutup. Tinggal logo Google yang ikut membesar; saya hilangkan, lalu PDF lama diganti versi ini dan dicatat di daftar link.

- _Langkah: Remove the logos, reprint, replace the PDFs, and record them in the notes_

Enam halaman Media Konsumen sudah tersimpan sebagai PDF di [bahan_diskusi/pdf/media-konsumen](bahan_diskusi/pdf/media-konsumen/):

| PDF | Isi |
|---|---|
| [1-keluhan-2025-04-25](bahan_diskusi/pdf/media-konsumen/1-keluhan-2025-04-25.pdf) | Tiket ditutup padahal internet masih mati, sitasi [2] |
| [2-keluhan-2025-04-28](bahan_diskusi/pdf/media-konsumen/2-keluhan-2025-04-28.pdf) | Tiga hari mati tanpa kepastian, sitasi [1] |
| [3-keluhan-2025-06-12](bahan_diskusi/pdf/media-konsumen/3-keluhan-2025-06-12.pdf) | Gangguan massal, satu rumah belum pulih, sitasi [3] |
| [4-tanggapan-2025-06-12](bahan_diskusi/pdf/media-konsumen/4-tanggapan-2025-06-12.pdf) | Tanggapan MyRepublic untuk nomor 3 |
| [5-keluhan-2025-06-19](bahan_diskusi/pdf/media-konsumen/5-keluhan-2025-06-19.pdf) | Total 8 hari internet mati |
| [6-tanggapan-2025-07-01](bahan_diskusi/pdf/media-konsumen/6-tanggapan-2025-07-01.pdf) | Tanggapan MyRepublic untuk nomor 5 |

Kalimat bukti utamanya sudah saya cek dan ada di tiap PDF. Alamat sumber dan tanggal akses (23 Des 2026) tertulis di halaman pertama. Menu, iklan, dan banner situs saya hilangkan karena menutupi teks, jadi tampilannya sedikit berbeda dari situs aslinya. Tautan ke tiap PDF juga sudah ada di [01-daftar-link.md](bahan_diskusi/01-daftar-link.md).

**Sebelum dipasang di appendix, sensor dulu data pribadinya.** PDF itu memuat nama dan ID pelanggan, dan PDF nomor 1 juga memuat foto teknisi. Jangan push folder ini ke repo `ai-roblox`, karena repo itu publik.

Skill: tidak ada

