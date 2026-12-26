# 4. Model dan machine learning yang dipakai

## Ringkasnya
- Tidak semua bagian butuh machine learning (ML). Banyak bagian cukup aturan biasa dan data dari sistem MyRepublic.
- Ada satu model yang **disediakan Meta**: model bahasa besar (LLM) di balik Meta Business Agent. Tim tidak melatihnya. Tim mengarahkannya lewat instruksi, knowledge base, dan aksi yang boleh dipakai.
- Ada dua model inti yang **bisa dibuat tim**: skor risiko churn dan deteksi lonjakan keluhan.
- Ada dua model **opsional**: deteksi frustrasi pelanggan dan prediksi waktu pulih.
- Untuk proposal fase 1 (31 Des) tim **tidak wajib melatih model**. Cukup rancangan, data yang dibutuhkan, dan cara mengukur. Prototipe dibuat di fase 3.
- Semua model buatan tim butuh data historis MyRepublic. Apakah data itu tersedia belum diketahui; untuk prototipe bisa dipakai data sintetis (buatan) yang diberi label jelas.

## Peta model
| Model | Jenis ML | Masukan | Keluaran | Dipakai oleh | Menjawab | Status |
|---|---|---|---|---|---|---|
| LLM Meta Business Agent | Generative AI (LLM) dengan pemanggilan aksi (tool calling) dan grounding ke knowledge base | Chat pelanggan, artikel knowledge base, hasil aksi | Balasan dan pilihan aksi | Pelanggan | Fragmented support | Inti, dari Meta |
| Skor risiko churn | Klasifikasi terawasi (supervised): regresi logistik sebagai baseline, lalu gradient boosting (LightGBM) | Fitur per pelanggan 90 hari terakhir | Peluang berhenti dalam 30 hari (0 sampai 1) | Dashboard, prioritas CS, agen AI | Churn | Inti |
| Deteksi lonjakan keluhan | Deteksi anomali deret waktu: rata-rata bergerak + z-score; opsi Isolation Forest | Jumlah chat keluhan per area per jam | Tanda "kemungkinan gangguan" di satu area | Pengirim kabar proaktif, tim operasional | Silent maintenance | Inti |
| Deteksi frustrasi | Klasifikasi teks (analisis sentimen): mulai dari aturan atau LLM; opsi IndoBERT | Teks chat | Skor frustrasi | Aturan eskalasi ke CS | Eskalasi tepat waktu | Opsional |
| Prediksi waktu pulih atau tiba teknisi | Regresi (gradient boosting) | Jenis gangguan, area, jam, beban teknisi | Estimasi menit | Pesan ke pelanggan | Silent maintenance | Opsional, tahap lanjut |

Evaluasi agen AI bukan model, tetapi cara menguji LLM: kumpulan percakapan uji (golden set) yang jawabannya sudah diketahui.

## Kaitan antar model
```
Data MyRepublic (CRM, tiket, gangguan) + percakapan WhatsApp
        |
        v
Tabel fitur per pelanggan ----> Skor risiko churn ----> Dashboard "pelanggan berisiko"
                                        |                    dan prioritas CS / agen
Chat keluhan per area per jam --> Deteksi lonjakan --> Kandidat gangguan --> dicek tim
                                                                            --> kabar proaktif
Chat pelanggan --> LLM Meta (pakai knowledge base + aksi) --> diagnosis, tiket, serah terima
        |                                                          |
        +------------- percakapan dan feedback disimpan <----------+
                          |
                          +--> bahan melatih ulang churn, evaluasi agen, perbaikan knowledge base
```
Lingkaran ini penting: setiap percakapan menambah data, dan data membuat model dan knowledge base makin baik.

## Model 1: LLM di Meta Business Agent
**Konsep.** LLM adalah model yang memprediksi kata berikutnya dari teks yang sangat banyak, sehingga bisa bercakap. Kelemahannya: bisa mengarang (halusinasi). Dua cara menjaganya:
- **Grounding:** agen menjawab berdasar knowledge base resmi (panduan troubleshooting, info paket, kebijakan). Mirip RAG (retrieval-augmented generation): cari dokumen yang relevan dulu, lalu jawab dari situ.
- **Tool calling:** untuk data pribadi atau real-time (status gangguan, slot teknisi), agen memanggil aksi ke server kita, bukan menebak.

**Analogi.** CS baru yang pintar bicara: diberi buku panduan (knowledge base) dan akses ke sistem kantor (aksi), dan dilarang mengarang jawaban di luar keduanya.

**Cara membuat.** Tulis instruksi peran dan batas agen; susun artikel knowledge base; definisikan aksi; tetapkan aturan eskalasi. Cara pasti Meta mengatur aksi dan knowledge base belum dicek: tanyakan di tech mentorship.

**Cara mengukur.** Golden set 50-100 percakapan uji: apakah jawaban benar, aksi yang dipanggil benar, eskalasi tepat. KPI di produksi: containment rate (kasus selesai tanpa CS), first contact resolution, CSAT.

**Kemampuan bawaan platform (mentorship Meta, slide 11).** Platform sudah punya cross-session memory (pelanggan lama dikenali lintas sesi) dan lapisan data perilaku yang bisa memicu pesan otomatis. Bagian ini tidak perlu dibangun ulang oleh tim. Yang tetap dibuat tim adalah data khusus MyRepublic: status gangguan, tiket, teknisi, dan dua model di bawah. Seberapa jauh pemicu bawaan Meta bisa memakai data dari sistem kita belum jelas; tanyakan ke Meta.

## Model 2: skor risiko churn
**Konsep.** Klasifikasi terawasi: model belajar dari contoh lama yang sudah diketahui hasilnya (berhenti atau tidak) untuk menebak pelanggan sekarang.

**Analogi.** Dokter menilai risiko pasien dari riwayat: makin sering sakit dan makin lama sembuhnya, makin tinggi risikonya.

**Fitur yang masuk akal** (dugaan awal, harus diuji):
- jumlah gangguan dan total jam internet mati 90 hari terakhir
- jumlah tiket dan rata-rata waktu penyelesaian
- jumlah eskalasi ke CS dan nilai feedback
- lama berlangganan dan jenis paket
- gangguan yang tidak dikabari lebih dulu

**Label:** pelanggan berhenti dalam 30 hari setelah tanggal potong.

**Langkah membuat.**
1. Kumpulkan data per pelanggan dari CRM, tiket, gangguan, dan percakapan.
2. Tentukan tanggal potong. Fitur hanya boleh dari sebelum tanggal itu, supaya tidak "bocor" informasi masa depan (data leakage).
3. Bagi data berdasarkan waktu: bulan lama untuk latih, bulan terbaru untuk uji. Jangan acak.
4. Baseline: regresi logistik. Mudah dijelaskan ke juri lewat koefisiennya.
5. Bandingkan dengan LightGBM. Pakai hanya kalau jelas lebih baik.
6. Ukur AUC (kemampuan mengurutkan) dan precision@100 (dari 100 pelanggan berisiko teratas, berapa yang benar berhenti).
7. Jelaskan alasan skor per pelanggan (koefisien atau SHAP) agar CS percaya.
8. Hitung skor setiap hari dan simpan ke database.

**Jebakan.** Churn jarang terjadi (kelas tidak seimbang): pakai class weight dan jangan menilai dengan akurasi saja. Data pribadi wajib mengikuti aturan perlindungan data; pakai hanya yang diizinkan MyRepublic.

**Kaitan ke KPI.** Pelanggan berisiko yang ditangani lebih dulu lalu bertahan, dikali pendapatan per pelanggan, menjadi angka finansial untuk bagian Business Impact. Angka pendapatan per pelanggan harus diminta ke MyRepublic.

## Model 3: deteksi lonjakan keluhan
**Konsep.** Deteksi anomali: mencari angka yang jauh dari biasanya. Kalau chat "internet mati" dari satu area tiba-tiba melonjak, kemungkinan ada gangguan, bahkan sebelum monitoring jaringan melaporkannya.

**Analogi.** Alarm asap: tidak tahu apa yang terbakar, tetapi tahu ada yang tidak biasa.

**Langkah membuat.**
1. Hitung chat keluhan per area per jam.
2. Hitung rata-rata dan simpangan baku untuk jam yang sama selama 4 minggu terakhir.
3. Tandai kalau z-score di atas 3 dan minimal sejumlah keluhan (misalnya 5) agar tidak ramai alarm palsu.
4. Kandidat gangguan dicek tim operasional atau dicocokkan dengan monitoring jaringan, baru dikirim kabar proaktif.

**Cara mengukur.** Berapa persen tanda yang benar-benar gangguan (precision), berapa gangguan yang tertangkap (recall), dan berapa menit lebih cepat dari laporan monitoring.

## Model opsional
- **Deteksi frustrasi:** mulai dari aturan sederhana (kata kasar, pesan berulang, permintaan "mau bicara dengan orang"). Kalau perlu, latih IndoBERT pada chat berlabel.
- **Prediksi waktu pulih:** regresi dari riwayat gangguan. Kerjakan hanya kalau data riwayat lengkap; sementara itu pakai estimasi dari tim teknis.

## Kaitan ke kriteria penilaian
| Kriteria | Model yang membantu |
|---|---|
| Meta Technology Implementation 15% | LLM Meta dengan knowledge base, aksi, dan pesan template |
| Solution & Value 20% | Kabar proaktif dari deteksi lonjakan, diagnosis oleh agen |
| Business Model & Impact 15% | Skor risiko churn menjadi angka pelanggan yang diselamatkan |
| Feasibility 10% | Mulai dari baseline sederhana, tahapan model jelas |

## Urutan belajar
1. Konsep dasar ML: data, fitur, label, latih dan uji.
2. Regresi logistik dan metrik klasifikasi (confusion matrix, precision, recall, AUC).
3. Data leakage dan pembagian berdasarkan waktu.
4. Gradient boosting (LightGBM) dan penjelasan model (SHAP).
5. Deteksi anomali deret waktu (z-score, rata-rata bergerak).
6. LLM, grounding atau RAG, tool calling, dan evaluasi LLM.

Alat yang lazim dipakai: Python, pandas, scikit-learn, LightGBM, dan Jupyter untuk eksplorasi.

## Istilah
| Istilah | Arti |
|---|---|
| Supervised learning | Belajar dari contoh yang sudah ada jawabannya |
| Fitur | Masukan model, misalnya jumlah gangguan |
| Label | Jawaban yang mau ditebak, misalnya berhenti atau tidak |
| Data leakage | Model tidak sengaja melihat informasi masa depan, sehingga nilainya palsu |
| AUC | Seberapa baik model mengurutkan yang berisiko di atas yang tidak |
| Precision | Dari yang ditandai, berapa yang benar |
| Recall | Dari yang seharusnya ditandai, berapa yang tertangkap |
| Anomali | Angka yang jauh dari biasanya |
| LLM | Model bahasa besar yang bisa bercakap |
| Grounding / RAG | Menjawab berdasar dokumen yang dicari dulu |
| Tool calling | LLM memanggil aksi ke sistem lain |
| Golden set | Kumpulan contoh uji yang jawabannya sudah diketahui |

## Cek pemahaman
1. Kenapa data churn harus dibagi berdasarkan waktu, bukan diacak?
2. Kalau deteksi lonjakan terlalu sering salah alarm, angka apa yang Anda ubah dulu?
3. Model mana yang tidak dilatih tim sama sekali, dan bagaimana tim tetap mengendalikannya?
