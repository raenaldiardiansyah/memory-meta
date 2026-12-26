# Catatan diskusi proposal MyRepublic

Dirapikan 23 Des 2026, ditambah 26 Des 2026. Batas kirim proposal: **31 Des 2026, 23.59 WIB**.

| Isi folder | Keterangan |
|---|---|
| `00-catatan-diskusi.md` | File ini: ringkasan semua hasil diskusi |
| [01-daftar-link.md](01-daftar-link.md) | Semua link beserta captionnya |
| [02-chat-asli.txt](02-chat-asli.txt) | Teks chat asli, tidak diubah selain gambar yang diganti nama filenya |
| [proposal-gabungan-myrepublic.docx](proposal-gabungan-myrepublic.docx) | Gabungan Word tim dan draf MyRep Pulse, dibuat 26 Des 2026. Rinciannya di bagian 11 |
| `gambar/` | 24 gambar dalam 5 kelompok |
| `pdf/` | 4 PDF dari folder Downloads/META AI, dan 6 salinan halaman Media Konsumen di `pdf/media-konsumen/` |

Bagian bertanda **Catatan** adalah hasil pengecekan saat merapikan, bukan isi diskusi asli.

## 1. Ide solusi dari diskusi

1. **Agen yang bisa mengingatkan pelanggan (reminder).**
2. **Agen menerima berbagai variasi pertanyaan.** Kalau pembahasannya sudah sangat dalam, percakapan diarahkan ke agen manusia.
3. **Celah di WhatsApp:** belum ada fitur pembayaran native.
4. **Posisi agen:** ibarat menjadi sales.

**Catatan:**
- **Nomor 1 punya dasar kuat.** Jurnal Telkom Karawang mencatat perbaikan terhambat karena pelanggan tidak ada di rumah saat teknisi datang, dan menyarankan komunikasi yang lebih baik (hal. 10635). Reminder jadwal teknisi langsung menjawab masalah itu.
- **Nomor 2 sejalan dengan arahan panitia.** Posting 1ENGAGE meminta alur chat yang jelas kapan diserahkan ke manusia.
- **Nomor 3 benar untuk Indonesia, tetapi jangan ditulis "WhatsApp belum punya pembayaran native".** Slide Movida dari Meta justru menampilkan "Native payment with saved credit card", dan fitur itu sudah ada di India dan Brasil. Untuk Indonesia tidak ditemukan peluncuran resmi; yang ada adalah solusi pihak ketiga seperti DOKU PayChat. Pastikan ke mentor Meta. Sumbernya ada di daftar link.
- **Nomor 4 perlu diputuskan tim.** Tantangan resmi MyRepublic adalah dukungan **purnajual**: diagnosis, kabar teknisi, dan penyelesaian yang terverifikasi. Kalau agen diposisikan sebagai sales, proposal bisa keluar dari tantangan. Fungsi sales lebih aman sebagai tambahan, misalnya menawarkan upgrade setelah gangguan selesai.

## 2. Struktur dan jatah halaman

Aturan panitia 8-10 halaman, tidak termasuk cover dan appendix.

| No | Bagian | Halaman |
|---|---|---|
| 1 | Executive Summary | 1 |
| 2 | Problem Statement & Market Opportunity | 2 |
| 3 | Strategic Solution | 1 |
| 4 | Target Persona & User Journey Blueprint | 1 |
| 5 | Technical Feasibility & Ecosystem | 2 |
| 6 | Go-To-Market & Customer Journey | 1 |
| 7 | Business Impact | 1 |
| | **Total** | **9** |

**Catatan:** masih ada sisa 1 halaman. Strategic Solution berkaitan dengan kriteria berbobot terbesar (Solution & Value Proposition, 20%), jadi sisa itu paling berguna di sana.

## 3. Draf Problem Statement

Teks asli dari diskusi, tidak diubah:

> Gangguan koneksi internet tidak hanya berdampak pada terhentinya layanan, tetapi juga dapat menimbulkan ketidakpastian bagi pelanggan mengenai penyebab gangguan, proses penanganan, dan estimasi waktu pemulihan. Sejumlah keluhan pelanggan MyRepublic yang dipublikasikan melalui Media Konsumen sepanjang 2025 menunjukkan beberapa permasalahan dalam proses penanganan gangguan. Salah satu pelanggan melaporkan bahwa gangguan internet berlangsung selama beberapa hari dan mengharuskannya melakukan tindak lanjut berulang kali karena belum memperoleh kepastian waktu perbaikan [1]. Keluhan lainnya menyebutkan bahwa pelanggan tidak menerima informasi lanjutan setelah laporan dibuat, bahkan terdapat kasus ketika status tiket dinyatakan selesai meskipun koneksi internet pelanggan masih belum berfungsi [2]. Selain itu, terdapat laporan gangguan yang dialami oleh beberapa pelanggan di wilayah yang sama, tetapi pelanggan masih menghadapi keterbatasan informasi mengenai perkembangan pemulihan jaringan [3].
>
> Temuan tersebut memperlihatkan adanya peluang untuk meningkatkan transparansi komunikasi dan kesinambungan penanganan gangguan, terutama ketika pelanggan harus menunggu proses perbaikan teknis. Dalam kondisi tersebut, pelanggan berpotensi menghubungi layanan pelanggan berulang kali hanya untuk memperoleh informasi mengenai status laporan yang telah disampaikan. Situasi ini dapat menambah beban komunikasi bagi tim layanan pelanggan sekaligus memperpanjang ketidakpastian yang dirasakan pelanggan. Oleh karena itu, diperlukan pendekatan layanan yang tidak hanya menerima laporan gangguan, tetapi juga mampu mengidentifikasi keterkaitan laporan dengan insiden jaringan, memberikan panduan penanganan awal, serta menyampaikan perkembangan pemulihan secara proaktif. Pendekatan tersebut diharapkan dapat menciptakan proses pemulihan layanan yang lebih transparan, terkoordinasi, dan berorientasi pada kepastian bahwa koneksi pelanggan telah kembali berfungsi.

### Pasangan sitasi

Draf asli belum menyebut link untuk tiap nomor. Pasangan di bawah disusun dengan mencocokkan isi artikel.

| Sitasi | Artikel | Isi yang mendukung |
|---|---|---|
| [1] | [Keluhan 28 Apr 2025](https://mediakonsumen.com/2025/04/28/surat-pembaca/pelayanan-perbaikan-gangguan-internet-myrepublic-memakan-waktu-berhari-hari) | Internet mati 26-28 April. Pelanggan berkali-kali menghubungi CS tanpa mendapat kepastian waktu selesai |
| [2] | [Keluhan 25 Apr 2025](https://mediakonsumen.com/2025/04/25/surat-pembaca/layanan-perbaikan-myrepublic-memakan-waktu-dan-tidak-kunjung-selesai) | Tidak ada kabar setelah laporan tercatat. Tiket dinyatakan selesai di aplikasi, padahal internet belum pulih |
| [3] | [Keluhan 12 Jun 2025](https://mediakonsumen.com/2025/06/12/surat-pembaca/perbaikan-gangguan-internet-myrepublic-memakan-waktu-berhari-hari-dan-sangat-tidak-jelas) | Tetangga mengalami gangguan yang sama dan WhatsApp MyRepublic menyebut gangguan massal. Tetangga pulih, pelanggan ini belum, dan ia meminta akses info progres |

**Catatan untuk draf:**
- Ganti "sepanjang 2025" menjadi "pada April-Juni 2025", karena semua keluhan yang dipakai berasal dari periode itu.
- Keluhan ini membuktikan masalahnya **pernah terjadi**, bukan seberapa sering. Seberapa sering harus dijawab lewat wawancara atau survei, yang juga lebih dihargai juri (kick-off, 56:15).
- Panitia meminta proposal tidak disusun dengan AI (56:55). Tulis ulang draf dengan kata-kata tim sendiri.

## 4. Market Opportunity: kerangka dari enam gambar

| Gambar | Isi |
|---|---|
| [1. Sembilan blok](gambar/market-opportunity/1-sembilan-blok-bmc.jpg) | Partners, activities, value proposition, customer relationships, customer segments, costs, resources, revenue streams, channels |
| [2. Delapan faktor](gambar/market-opportunity/2-delapan-faktor.jpg) | Customer, inovasi teknologi, pesaing langsung, pesaing tidak langsung, lingkungan, ekonomi, hukum dan regulasi, tren internasional |
| [3. Delapan analisis](gambar/market-opportunity/3-delapan-analisis.jpg) | Segmentasi konsumen, situasi pembelian, pesaing langsung, pesaing tidak langsung, lingkungan, pasar luar negeri, diversifikasi, produk pelengkap |
| [4. Empat tipe peluang (Semrush)](gambar/market-opportunity/4-empat-tipe-peluang-semrush.jpg) | Audiens yang belum terlayani, inovasi teknologi, perubahan sosial, intervensi regulasi |
| [5. Sepuluh contoh](gambar/market-opportunity/5-sepuluh-contoh.jpg) | Pasar niche, menyederhanakan produk rumit, ekspansi wilayah, alternatif terjangkau, teknologi baru, perubahan regulasi, solusi ramah lingkungan, inovasi model bisnis, demografi terabaikan, perubahan gaya hidup |
| [6. Lima pertanyaan](gambar/market-opportunity/6-lima-pertanyaan.jpg) | Untung atau tidak? Lebih baik dari pesaing? Punya sumber daya? Bisa dijangkau dengan biaya efektif? Manfaatnya meyakinkan pasar? |

**Catatan:**
- **Saran: pakai gambar 4 sebagai kerangka.** Isinya hanya empat poin, jadi muat di jatah 2 halaman bersama Problem Statement.
- Gambar 1 sebenarnya Business Model Canvas, bukan analisis peluang pasar. Lebih cocok untuk bahan Business Impact.

Usulan isi kerangka gambar 4:

| Tipe | Bahan yang sudah ada |
|---|---|
| Audiens yang belum terlayani | Pelanggan ISP yang menunggu perbaikan tanpa kabar. ISP dan telekomunikasi juga belum dicontohkan di slide 20 Meta |
| Inovasi teknologi | Meta Business Agent di WhatsApp; pasar conversational commerce USD 12,6 miliar (2026) menjadi 22,6 miliar (2031), slide 7 |
| Perubahan sosial | Pelanggan ISP Indonesia 19.239.733 pada 2025, naik 17,98% (Komdigi). 74% nyaman memakai AI untuk berinteraksi dengan brand, slide 9 |
| Intervensi regulasi | Belum ada bahan. Cari aturan perlindungan konsumen atau standar layanan internet, atau lewati poin ini |

## 5. Arahan 1ENGAGE di Instagram

Dari posting "4 Things That Make Your Team's Proto...". Slide 1 dari 4 belum ada filenya.

| Slide | Pesan | Artinya untuk proposal |
|---|---|---|
| [2](gambar/instagram-1engage/2-love-the-problem-dan-keep-chat-human.jpg) | **Love with the problem, not the feature:** mulai dari masalah pelanggan yang spesifik dan terukur | Problem Statement butuh angka, bukan hanya cerita |
| [2](gambar/instagram-1engage/2-love-the-problem-dan-keep-chat-human.jpg) | **Keep chat flows human:** ringkas, personal, terarah, dan jelas kapan diserahkan ke manusia | Tulis aturan serah terima di User Journey |
| [3](gambar/instagram-1engage/3-prove-business-impact.jpg) | **Prove the business impact:** waktu respons turun, konversi naik, biaya operasional turun | Pilih KPI dari jenis ini |
| [4](gambar/instagram-1engage/4-working-demo.jpg) | **Working demo > 50 slides:** demo singkat lebih meyakinkan | Berlaku untuk prototipe. Fase 1 belum mewajibkan aplikasi jadi |

## 6. Ringkasan chat ChatGPT

**Konsep yang terakhir dibahas:** *Intelligent Outage & Service Recovery Agent* (nama produk: MyRepublic SmartCare). Pelanggan melapor sekali, lalu agen mengurus kelanjutannya sampai internet benar-benar pulih.

**Alur:**

1. **Laporan masuk** dari pelanggan lewat WhatsApp, atau dari sistem pemantauan jaringan.
2. **Verifikasi pelanggan** dan ambil data layanan serta riwayat gangguan.
3. **Diagnosis:** gangguan wilayah, masalah di rumah pelanggan, atau belum diketahui.
4. **Tindakan:** hubungkan ke insiden yang sudah tercatat, pandu perbaikan mandiri, atau buat tiket dan teruskan ke teknisi.
5. **Kabar proaktif** setiap status berubah.
6. **Konfirmasi pelanggan.** Kalau internet belum normal, tiket dibuka kembali.

**Tiga pembeda:** banyak laporan dihubungkan ke satu insiden, konteks tidak hilang antar percakapan, dan kasus ditutup hanya setelah pelanggan mengonfirmasi.

**KPI yang diusulkan:** Mean Time to Diagnose, First Contact Resolution, Repeat Contact Rate, Notification Delivery Time, Mean Time to Resolution, Verified Resolution Rate.

**Demo yang diusulkan:** gangguan massal (1 insiden, 10 pelanggan), masalah WiFi di rumah, dan masalah yang harus dieskalasi.

**Batasan:** Meta Business Agent tidak otomatis bisa membaca status jaringan atau membuat tiket. Itu butuh integrasi dengan sistem MyRepublic; prototipe memakai data simulasi.

## 7. Daftar masalah pelanggan ISP

| Kategori | Masalah | Penjelasan |
|---|---|---|
| **Konektivitas dan fisik** (Layer 1-2) | Kabel fiber putus (FO cut) | Galian jalan, tiang tumbang, terbakar, atau gigitan hewan pengerat di jalur distribusi atau dropcore |
| | Redaman tinggi / LOS | Splicing kurang sempurna, konektor kotor atau longgar di ODP/ODC/roset, atau patchcord tertekuk. Lampu LOS merah atau koneksi putus-nyambung |
| | Perangkat ONT/router | Hang, terlalu panas, adaptor rusak, atau port LAN turun dari 1 Gbps ke 100 Mbps |
| | Interferensi WiFi lokal | Kanal 2.4 GHz padat atau sinyal terhalang dinding tebal; bukan masalah jalur ISP |
| **Kualitas dan performa** (Layer 3-4) | Latensi tinggi dan jitter | Routing memutar, antrean trafik penuh, atau gangguan kabel laut. Terasa saat bermain game dan video conference |
| | Bandwidth jenuh | Link utama, uplink OLT, atau peering penuh di jam sibuk; kecepatan jauh di bawah paket |
| | DNS bermasalah | Halaman web lambat terbuka walaupun speedtest dan ping normal |
| | IP publik dan CGNAT | Sulit port forwarding atau akses CCTV jarak jauh, atau IP masuk daftar hitam akibat pengguna lain |
| **Keamanan dan stabilitas** | DDoS dan trafik anomali | Link korporat dibanjiri trafik, atau perangkat pelanggan terinfeksi lalu diblokir otomatis |
| | BGP hijacking / route leak | Salah konfigurasi routing di pelanggan yang memakai BGP sendiri |
| **Layanan, tagihan, administrasi** | Pemulihan (MTTR) lama | Info gangguan massal kurang transparan, tiket lambat direspons, jadwal teknisi mundur |
| | Tagihan dan administrasi | Tagihan tetap berjalan saat gangguan panjang, layanan terisolir karena pembayaran telat tersinkron, sulit upgrade/downgrade |

**Catatan:**
- Case MyRepublic membahas pelanggan **rumahan**. BGP dan serangan DDoS terutama masalah pelanggan korporat, jadi bisa dikeluarkan dari proposal.
- Yang paling dekat dengan tantangan: **pemulihan lama, LOS, perangkat ONT, dan interferensi WiFi**.
- Daftar ini belum punya sumber. Untuk LOS, jurnal di bagian 8 bisa dikutip; sisanya masih perlu dicari.

## 8. PDF dari folder META AI

File asli di Downloads tidak dipindah; yang ada di sini adalah salinan dengan nama baru.

| File | Isi | Kegunaan |
|---|---|---|
| [1. Jurnal gangguan internet Telkom Karawang](pdf/1-jurnal-gangguan-internet-telkom-karawang-2024.pdf) | Larasati dkk., "Monitoring dan Analisis Respons Pengguna terhadap Gangguan Jaringan Internet di PT. Telkom Witel Karawang", JATI Vol. 8 No. 5, Oktober 2024, hal. 10630 dst. (7 halaman). Nama asli: `10023-Article Text-46259-1-10-20240929.pdf` | **Bisa dikutip.** Penyebab LOS, dan perbaikan terhambat karena pelanggan tidak di rumah serta koordinasi kurang. Objeknya Telkom, jadi tulis sebagai kondisi ISP lain, bukan bukti untuk MyRepublic |
| [2. Contoh proposal LaQris](pdf/2-contoh-proposal-laqris-hacknusa.pdf) | Proposal lomba Hacknusa tentang verifikasi QRIS, 11 halaman, bahasa Inggris. Nama asli: `TK4806_Hackathon.pdf` | **Contoh susunan saja:** masalah dengan angka, solusi, PoC, arsitektur, keamanan, skala |
| [3. Contoh slide LaQris](pdf/3-contoh-slide-laqris-hacknusa.pdf) | Slide untuk proposal yang sama, 12 halaman. Nama asli: `LaQRIS (1).pdf` | **Contoh saja.** Fase 1 kita meminta dokumen, bukan slide |
| [4. Draf proposal MyRep Pulse](pdf/4-draf-proposal-myrep-pulse-2026-12-24.pdf) (ditambahkan 26 Des) | Draf proposal untuk case MyRepublic: sampul, 10 halaman isi, 4 halaman appendix. Dibuat 24 Des 2026 menurut data file. Nama asli: `SMH26-XXXXXX_University_MyRepublic.pdf` | **Draf, belum siap kirim.** Nama tim, kode tim, universitas, dan anggota masih kosong. Rinciannya di bawah |

**Catatan:** LaQris adalah karya untuk lomba lain. Jangan menyalin isinya, dan minta izin pembuatnya sebelum folder ini dibagikan ke luar tim.

### Isi draf MyRep Pulse

**Konsep:** agen WhatsApp yang mengabari gangguan sebelum pelanggan komplain, mendiagnosis lewat data jaringan, mengawal jadwal teknisi, dan menutup tiket setelah sinyal normal serta pelanggan mengonfirmasi. Penawaran paket baru muncul setelah koneksi sehat 7 hari, jadi purnajual tetap inti dan sales hanya tambahan.

| Bab | Halaman | Isi yang bisa dipakai |
|---|---|---|
| 2. Problem & Market | 2-3 | Empat pola keluhan, tabel empat kanal dukungan, data APJII dan WhatsApp |
| 3. Solution | 4-5 | Empat cabang diagnosis, batas scope MVP, pilot, dan di luar scope |
| 4. Persona & Journey | 6 | Dua persona dan empat pemicu serah terima ke manusia |
| 5. Technical | 7-8 | Diagram arsitektur, matriks integrasi, tiga lapis pencegah halusinasi |
| 6. GTM | 9 | Pilot 90 hari dalam tiga tahap |
| 7. Impact | 10 | Potensi Rp337,5 juta per bulan untuk 100.000 pelanggan (skenario moderat) |

**Catatan sebelum dipakai:**
- **Angka Rp337,5 juta memakai input asumsi.** Hitungannya cocok, tetapi Rp255 juta di antaranya bergantung pada asumsi 25.000 tiket per bulan dan 60% selesai otomatis.
- **Aturan penutupan tiket bertentangan.** Halaman 4 menulis tiket hanya ditutup setelah pelanggan mengonfirmasi, tetapi Appendix B.3 menutup otomatis setelah 24 jam tanpa respons.
- **Belum ada wawancara.** Persona Raka dan Ibu Dina adalah rekaan, sedangkan hasil validasi ikut dinilai.
- Hapus checklist dan petunjuk pengisian di sampul dan Appendix C sebelum dikirim.
- Empat DOI jurnal di Appendix D (Ahn, Buell, Honora, McCollough) cocok dengan data Crossref. Kesesuaian isi jurnal dengan klaimnya belum dicek.

## 9. Gambar lain

### Keluhan dan situs

| Gambar | Caption |
|---|---|
| [TikTok Jujungnet](gambar/keluhan-pelanggan/tiktok-jujungnet-2024-07-15.jpg) | Miraishop20, 15 Jul 2024: keluhan tidak direspons lebih dari 30 menit, dan CS serta sales lambat. **Ini keluhan untuk Jujungnet, bukan MyRepublic**, dan ada label "Konten promosi". Pakai hanya sebagai gambaran ISP lain. Jangan tampilkan wajahnya di proposal |
| [Situs MyRepublic](gambar/situs-myrepublic/1-myrepublic-fiber.jpg) | 100% fiber optic, download dan upload simetris 1:1, unlimited. Ada nomor WhatsApp Call/Chat resmi, jadi **jangan menulis bahwa MyRepublic belum punya layanan WhatsApp** |
| [MyRepublic Air](gambar/situs-myrepublic/2-myrepublic-air-5g.jpg) | Internet rumah 5G FWA hingga 100 Mbps, harga "100 ribuan", unlimited, dan bisa dipasang sendiri |

### Slide mentoring Meta, 16 Des 2026

Isi lengkap tiap slide ada di [rekap](../rekap_live/rekap.md).

| Slide | Caption |
|---|---|
| [Pembuka](gambar/slide-meta-16-des/00-pembuka-agentic-economy.jpeg) | Lima fondasi agentic economy: identity, relationships, messaging, commerce, models |
| [7](gambar/slide-meta-16-des/07-agen-ai-dorong-pertumbuhan.jpeg) | Pasar conversational commerce USD 12,6 miliar (2026) menjadi 22,6 miliar (2031) |
| [8](gambar/slide-meta-16-des/08-peluang-dan-tuntutan.jpeg) | Peluang besar, tuntutan juga besar: 73% menyebut ada jarak antara ambisi AI dan penerapannya |
| [9](gambar/slide-meta-16-des/09-pelanggan-sudah-siap.jpeg) | Pelanggan sudah siap: 74% nyaman memakai AI untuk berinteraksi dengan brand |
| [10](gambar/slide-meta-16-des/10-percakapan-makin-sulit.jpeg) | Percakapan makin sulit dikelola: pelanggan mengulang cerita, tim support kewalahan |
| [11](gambar/slide-meta-16-des/11-keunggulan-platform.jpeg) | Enam keunggulan Meta Business Agent Platform |
| [12](gambar/slide-meta-16-des/12-personalisasi-skala-besar.jpeg) | Personalisasi dalam skala besar dan serah terima ke manusia |
| [13](gambar/slide-meta-16-des/13-funnel-management.jpeg) | AI-enabled funnel management |
| [18](gambar/slide-meta-16-des/18-satu-percakapan.jpeg) | Satu percakapan untuk semua titik kontak (contoh Zoomture) |
| [20](gambar/slide-meta-16-des/20-berbagai-industri.jpeg) | Pemakaian di berbagai industri; ISP belum dicontohkan |
| [23](gambar/slide-meta-16-des/23-movida.jpeg) | Studi kasus Movida: booking dan bayar di dalam chat |
| [24](gambar/slide-meta-16-des/24-deliveroo.jpeg) | Studi kasus Deliveroo: menjangkau kembali pelanggan yang pergi |

## 10. Yang perlu diputuskan atau dikerjakan tim

- [ ] Putuskan posisi agen: purnajual sebagai inti dengan sales sebagai tambahan, atau sales sebagai inti.
- [ ] Wawancara pelanggan internet rumah, dan catat siapa respondennya.
- [ ] Tulis ulang draf Problem Statement dengan kata-kata tim dan perbaiki sitasinya.
- [ ] Isi Market Opportunity dengan kerangka gambar 4.
- [ ] Tanyakan ke mentor Meta soal pembayaran native di Indonesia dan cara agen memanggil sistem luar.
- [ ] Simpan slide 1 dari posting Instagram 1ENGAGE.

## 11. Proposal gabungan (26 Des 2026)

File: [proposal-gabungan-myrepublic.docx](proposal-gabungan-myrepublic.docx). Isinya sampul, 10 halaman isi (batas maksimal), dan 8 halaman lampiran. Dokumen OneDrive tim tidak diubah.

**Keputusan yang dipakai:**
- Nama solusi MyRep Pulse, dengan purnajual sebagai inti dan penawaran paket sebagai tambahan.
- Tiket ditutup hanya setelah koneksi terukur normal **dan** pelanggan mengonfirmasi. Tanpa jawaban, agen mengingatkan setelah 24 dan 72 jam, lalu CS menghubungi. Tidak ada penutupan otomatis.
- Angka DSSA terbukti: 1.850.787 pelanggan (+102,9%) dan 10.518.757 homepass (+64,1%), slide 19-20 paparan publik DSSA 9 Juni 2026.
- Nilai bulanan ditulis sebagai simulasi: Rp315 juta (moderat). Bila tiket hanya 10.000 dan 40% selesai tanpa CS, nilainya Rp128 juta. Angka lama Rp337,5 juta dan Rp150,5 juta masih menghitung penawaran paket.

**Dibuang dari draf MyRep Pulse karena tidak terbukti atau tidak cocok dengan sumbernya:** target 3,5 juta pelanggan, WhatsApp 90,8%-92,7%, balik modal 2-4 bulan, angka teknis Meta (1.000 permintaan per jam, batas 15 detik), klaim produktivitas pemula 34-35% (diganti rata-rata 15% dari abstraknya), dan jurnal Ahn dkk. (abstraknya tidak bisa dibaca).

**Revisi kedua, 26 Des 2026:**
- Pembeda diubah. MAIRA dan ADIS sudah bisa mengecek kondisi jaringan, jadi MyRep Pulse menonjolkan kabar proaktif, kepastian teknisi, dan konfirmasi pemulihan (Tabel 3).
- Peran 1ENGAGE ditambahkan: pengiriman pesan, live agent, dan integrasi API. Pembagian ini usulan tim dan perlu ditanyakan ke mentor.
- WhatsApp Flows dan pesan template kategori utility disebut di Bab 3 dan 5.
- Diagram arsitektur digambar ulang, termasuk katalog dan payment gateway. Persona petugas CS dan perjalanan Ibu Dina ditambahkan.
- Tabel integrasi dipindah ke Lampiran B1 agar isi tetap 10 halaman.
- Perlu dicek tim: artikel Jakarta Post tentang MAIRA hanya terbaca dari cuplikan pencarian, tahun terbit artikel ADIS disimpulkan dari alamat gambarnya, dan fitur aplikasi MyRep belum bisa dibaca.

**Pembagian fitur, keputusan 26 Des 2026:**
- Fitur utama: Kabar proaktif, Diagnosis otomatis, Pengawalan teknisi, dan Selesai terverifikasi (andalan).
- Fitur pendukung: Serah terima ke CS dan Panduan Wi-Fi rumah.
- Pengembangan lanjutan, bukan fokus: tautan pembayaran, penilaian setelah pulih, penawaran paket, dan SMS cadangan.
- Akibatnya, penawaran paket (Rp22,5 juta) keluar dari simulasi, dan kepuasan pada pilot diukur dengan survei singkat.

**Yang harus diisi tim (ditandai kuning):** identitas tim, hasil wawancara di Bab 4 dan Lampiran D, serta peran anggota di Lampiran C. Tulis ulang teksnya dengan kata-kata tim sebelum dikirim.
