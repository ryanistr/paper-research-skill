# Akses PDF saat situs mendeteksi bot

Gunakan saat `find_pdf` atau `download_paper` gagal, mengembalikan error, atau menghasilkan berkas yang tidak bisa dipakai. **Kegagalan mengambil PDF bukan bukti paper tidak ada, bukan bukti paper tidak relevan, dan bukan alasan diam-diam menggantinya dengan paper yang lebih lemah.** Sumber yang paling akurat untuk klaim tertentu tetap harus dikejar sampai jalur wajar habis.

## 1. Klasifikasikan hambatan sebelum bereaksi

Simpan pesan error persis, identifier yang dipakai, URL/halaman yang terlibat bila tersedia, dan waktu percobaan. Bedakan tiga kelas:

| Kelas | Contoh bukti dari tool/halaman | Tindakan |
|---|---|---|
| **Bot/teknis (masih bisa diakses lewat jalur lain)** | "bot detected", 403/503 dengan challenge, "Just a moment...", CAPTCHA, "enable JavaScript", "too many requests", halaman verifikasi Cloudflare, respons HTML dari URL PDF, atau pesan generik `No usable PDF could be downloaded for this paper.` / `No usable PDF could be found for this paper.` | Lanjutkan ke tangga fallback di bawah. Jangan menyimpulkan paper tidak tersedia atau menyimpulkan publisher memblokir tanpa bukti dari halaman. |
| **Terbatas secara sah (genuine lock)** | Halaman login/akun, paywall/subscription, "institutional access required", pembayaran, verifikasi identitas, takedown | Hentikan percobaan. Laporkan ke user dan tawarkan alternatif. Jangan mencoba memotong autentikasi atau paywall. |
| **Berkas rusak/salah** | File bukan PDF, sangat kecil/kosong, judul tidak cocok, ekstraksi gagal, hanya abstrak | Perlakukan sebagai gagal; cari versi lain dan verifikasi identitas PDF sebelum dipakai. |

Challenge bot yang muncul di browser nyata sering selesai sendiri; itu bukan akses terlarang. CAPTCHA yang memerlukan manusia, login, atau pembayaran adalah batas yang harus dilaporkan. Batasi retry: beberapa percobaan terarah, bukan spam. Jangan mengklaim berhasil melewati CAPTCHA atau login.

**Aturan stop keras:** pesan generik `No usable PDF could be downloaded for this paper.` dan `No usable PDF could be found for this paper.` tidak boleh dijadikan alasan berhenti. Setelah satu kegagalan dengan identifier yang sama, **dilarang mengulang `download_paper` dengan identifier/filename yang sama**. Satu retry hanya boleh dengan identifier berbeda (DOI lain, PMID/PMCID, arXiv ID, atau judul persis dari `get_paper`). Jika retry itu gagal atau tidak ada identifier lain, pindah wajib ke browser dan jalur alternatif di bagian 2. Mengulang alat yang sama beberapa kali sampai habis bukan fallback dan merupakan kegagalan prosedur.

**Gerbang laporan wajib.** Dilarang mengakhiri giliran dengan daftar URL, saran "unduh manual", atau kesimpulan "publisher memblokir" sebelum semua ini benar-benar terjadi dan tercatat:

1. satu retry dengan identifier berbeda atau bukti bahwa tidak ada identifier lain;
2. percobaan `zotero_add_item` dengan `attach_mode: "auto"` bila Zotero tersedia;
3. satu navigasi browser nyata ke DOI/halaman publisher, berikut snapshot atau network request yang menunjukkan hasilnya;
4. bila ada dialog/popup, penanganan dengan `browser_handle_dialog`/`browser_tabs`;
5. bila masih gagal, percobaan salinan terbuka (PMC/arXiv/repository).

Jika alat browser gagal dijalankan, laporkan error alat itu secara eksplisit. Jika kelima langkah belum terjadi, laporan tersebut dianggap gagal prosedur, bukan hambatan eksternal. Error `Routes tried` dari server bukan bukti bahwa browser sudah dicoba.

## 2. Tangga fallback : jangan langsung mengganti paper

1. **Satu identifier alternatif.** Panggil `find_pdf`/`download_paper` dengan PMID/PMCID, arXiv ID, atau judul persis dari `get_paper`. Jangan ulang DOI/filename yang sama. Satu retry saja.
2. **Coba Zotero.** Jika server `zotero` tersedia, gunakan `zotero_add_item` dengan DOI dan `attach_mode: "auto"` agar Zotero mencari PDF open access lewat jalurnya sendiri. Lalu `zotero_get_item_children`, `zotero_get_attachment_path`, atau `zotero_get_item_fulltext` untuk membaca. Ini juga memenuhi aturan bahwa sitasi harus berasal dari item Zotero. Jika gagal, catat errornya dan lanjut.
3. **Buka halaman asli dengan browser nyata.** Playwright MCP sudah dikonfigurasi headless (`--headless --browser chrome`); jangan mengganti ke mode berjendela kecuali user memintanya. Temukan alat browser yang tersedia di harness lewat discovery (misalnya `search({namespace: "playwright"})`; di harness dengan alat browser langsung, gunakan itu). Navigasi ke resolver DOI (`https://doi.org/<DOI>`) atau halaman publisher dari metadata. Gunakan snapshot/screenshot untuk melihat challenge, tunggu javascript/challenge selesai, terima cookie bila diperlukan, lalu ikuti tautan PDF/download yang terlihat. Periksa network requests untuk menemukan URL PDF sebenarnya. Playwright MCP mencatat `Downloaded file ...` dan menyimpan hasil unduhan di direktori `.playwright-mcp/` pada workspace root; gunakan path absolut yang sebenarnya, bukan path yang dikarang. Jika browser tidak bisa menyimpan berkas, pakai URL hasil inspeksi browser dengan unduhan shell yang diizinkan, bukan berhenti.

### Dialog dan popup

Agen wajib mengambil alih bila browser berhenti karena dialog atau tab baru:

- Jika tool navigation/click melaporkan dialog tertunda atau aksi tampak macet, panggil `browser_handle_dialog` terlebih dahulu lalu ulang aksi. Gunakan snapshot/network requests untuk membaca teks dialog sebelum memutuskan.
- Terima dialog alert/confirm yang hanya melanjutkan unduhan atau menutup pemberitahuan. Tolak dialog yang meminta pembayaran, installations, pemberian izin sensitif, atau persetujuan syarat yang tidak diminta user. Untuk prompt, isi hanya nilai nonsensitif yang memang diperlukan untuk melanjutkan; jika tidak ada, laporkan.
- Jika link membuka popup/tab baru, panggil `browser_tabs` dengan `action: "list"`, pilih tab baru dengan `action: "select"`, lalu lanjutkan dari tab itu. Tutup tab lama hanya setelah berkas/klaim diekstrak.
- Gunakan `browser_wait_for` dengan batas singkat bila challenge JavaScript masih berjalan, lalu ambil snapshot lagi. Jangan menunggu tanpa batas.
- Jika yang muncul adalah CAPTCHA manusia, login, paywall, atau persetujuan institusi, itu `genuinely_locked`: hentikan dan laporkan. Jangan mengklaim berhasil melewatinya.
- Semua tindakan dialog/popup dicatat dalam laporan: teks dialog, keputusan accept/dismiss, tab yang dipakai, dan hasil akhirnya.
4. **Cari salinan terbuka yang sah.** Dari metadata dan halaman resmi, cek arXiv, PubMed Central/PMCID, repository institusi, halaman penulis, versi preprint publisher, atau tautan "open access"/"free PDF". Jika memakai pencarian web, cocokkan judul, penulis, tahun, dan DOI dengan paper target sebelum memakai berkas. Jangan menerima mirror atau PDF yang identitasnya tidak bisa dibuktikan.
5. **Periksa dokumen yang mengutipnya.** `get_citation_graph` dapat menemukan karya yang mereproduksi angka/tabel yang dibutuhkan. Ini **bukan pengganti** paper asli: bisa dipakai hanya sebagai bukti sekunder dengan label eksplisit, dan sumber primer tetap dicatat sebagai belum terbaca.
6. **Tetap terikat pada klaim.** Sebelum menerima pengganti, uji apakah ia benar-benar mendukung klaim yang sama (populasi, metode, angka). Paper mudah diunduh tetapi salah objek lebih buruk daripada paper tepat yang belum terbaca. Jangan memperlemah klaim hanya agar cocok dengan sumber yang tersedia.

## 3. Verifikasi berkas yang berhasil diunduh

Catat path absolut dan SHA-256 yang dikembalikan `download_paper`. Untuk berkas dari browser/unduhan lain, catat asal tepat (URL halaman dan tautan final) dan lakukan pemeriksaan yang sama:

- diawali `%PDF`, dapat dibuka, bukan halaman HTML/robot check;
- judul, penulis, tahun, dan DOI/ID sesuai `get_paper`;
-versi yang dibaca dicatat (preprint vs versi terbit);
- ekstrak dengan `markitdown` sebelum dipakai sebagai bukti;
- untuk angka/tabel/kutipan, cari bukti pada teks penuh dan simpan halaman/section/table/figure.

Jika berkas tidak lulus pemeriksaan, kembali ke tangga fallback dengan status `bad_file`, bukan `verified`.

## 4. Jika semua jalur wajar gagal

Laporkan kepada user **sebelum** menulis sitasi yang bergantung pada full text:

- identitas paper persis: judul, penulis, tahun, venue, DOI/ID (dari tool);
- kelas hambatan: `bot_detected` / `genuinely_locked` / `bad_file`, disertai pesan error atau tampilan halaman yang menjadi dasar;
- jalur yang sudah dicoba dan mana yang gagal karena apa;
- **usulan judul alternatif yang sudah diverifikasi** dari `search_papers` (minimal judul + DOI/ID + alasan mengapa relevan untuk klaim yang sama), atau opsi agar user menyediakan PDF/akses institusi;
- status klaim: `unsupported_pending_source`, `abstract_only`, atau `secondary_evidence_only`:pilih yang jujur. Jangan menulis "sudah diverifikasi" untuk paper yang belum terbaca.

Contoh ringkas:

> Paper `10.xxxx/yyyy` ("...") paling sesuai untuk klaim di Bagian X, tetapi `find_pdf`/`download_paper` ditolak dengan bot challenge dan halaman publisher masih menampilkan verifikasi. Sudah dicoba DOI, PMID, browser, dan arXiv; tidak ada salinan terbuka yang cocok. Belum bisa memverifikasi klaim dari teks penuh. Alternatif terverifikasi: "<judul A>" (DOI ...) dan "<judul B>" (DOI ...), keduanya membahas [aspek yang sama]. Kirim PDF atau pilih alternatif bila ingin sitasi tetap dimasukkan.

Audit/check mengikuti aturan yang sama: full text yang terhalang menghasilkan verdict **belum dapat diverifikasi**, bukan "valid", bukan pula "halusinasi".

## 5. Pencatatan

Tambahkan ke ledger: kolom `Access status` (`downloaded`, `bot_detected`, `genuinely_locked`, `bad_file`, `unverified`), identifier, sumber/path, `checkedAt`, dan versi. Hubungan klaim–sumber yang belum terbaca ditandai; jangan mengosongkan kolom bukti seolah sudah lengkap.
