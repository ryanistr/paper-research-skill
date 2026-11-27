---
name: paper-research
description: Scientific paper research, Zotero-backed citations, citation audits, and verified references in existing DOCX manuscripts with docx-mcp. Use for audit/check/review/validate citations, cek/periksa sitasi, detect hallucinated or mismatched references, bot-blocked PDF downloads, add citations to a DOCX, tambahkan sitasi ke naskah, analisis masalah/tujuan/solusi, literature review, cari paper ilmiah, ambil PDF, cek DOI, daftar pustaka, APA/IEEE/Vancouver/BibTeX, and jurnal/skripsi. Read the manuscript first; use Zotero MCP for citations unless the user explicitly opts out; verify each claim against the exact cited source, never memory.
---

# Paper research

Tujuan: setiap klaim di naskah bisa ditelusur ke paper nyata yang terverifikasi, bukan ke ingatan model.

**Aturan mutlak penulisan: dilarang memakai em-dash `—` (U+2014) di dalam naskah yang ditulis atau disunting saat skill ini dipakai.** Gunakan koma, titik, titik koma, titik dua, tanda kurung, atau kalimat ulang. Aturan ini berlaku pada isi, heading, abstrak, caption, tabel, catatan kaki/akhir, daftar pustaka, dan teks sitasi yang disisipkan. Saat audit, cari dan laporkan setiap kemunculan `—`. Detail di [writing.md](references/writing.md) dan [citation-audit.md](references/citation-audit.md).

**Gaya penulisan, tabel, dan integrasi skill lain:** padukan skill ini dengan prinsip `antislop-copywriting` (0 *em-dash*, 0 cetak tebal mekanis di paragraf isi, 0 pola daftar `**Label**:`, kalimat tidak menumpuk > 65 kata). Pertahankan istilah teknis Inggris lazim tetap dalam bahasa Inggris bercetak miring (*italic*), hindari notasi kode/variabel mentah (`T_c`, `[f32; 9]`, `(.rs)`), tanda kurung redundan (`(Terukur)`, `(6 bulan)`), dan istilah tidak natural (mis. `fusi`). Tulis justifikasi teknologi/metode secara kritis berbasis *trade-off* tanpa label meta pada judul subbab, susun tabel secara *human-readable* (baris butir `•`, bukan rantai `; ; ;`), ikuti ukuran huruf pedoman/template secara seragam (termasuk tabel Lampiran), dan gunakan `markitdown`/`pdftotext` untuk memeriksa PDF lokal sebelum mengutip. Detail di [writing.md](references/writing.md), [docx-citations.md](references/docx-citations.md), dan [zotero-citations.md](references/zotero-citations.md).

Server MCP sudah menangani pencarian, pengambilan PDF, dan pencocokan metadata. Kamu hanya perlu mencari paper, memeriksa bahwa paper itu relevan dan DOI-nya valid, lalu mengunduh berkasnya bila perlu dibaca.

## Rute sitasi Zotero : wajib kecuali user meminta tidak

Saat skill ini dipanggil, **semua sitasi wajib memakai server MCP `zotero`**, kecuali user secara eksplisit meminta tidak memakai Zotero. Baca [zotero-citations.md](references/zotero-citations.md) sebelum membuat, memberi nama, atau memformat sitasi. `paper-research` tetap dipakai untuk pencarian dan verifikasi DOI/retraksi, tetapi item yang dikutip harus menjadi item Zotero dan bentuk sitasinya diambil dari `zotero_export_bibliography`. Jika Zotero tidak terhubung atau tidak bisa diakses, laporkan error dan minta koneksi/kredensial atau opt-out eksplisit. Jangan diam-diam memakai sitasi dari `paper-research` atau ingatan.

## Rute naskah DOCX : baca sebelum riset

Untuk permintaan seperti `@paper-research use this skill and add citations to @something.docx`, **baca [docx-citations.md](references/docx-citations.md) dan muat skill `docx-mcp` terlebih dahulu**. Jika skill `docx-mcp` tidak tersedia di harness tertentu, pakai langsung alat MCP `docx-mcp` setelah menemukan skemanya melalui discovery. Baca judul lalu seluruh isi, termasuk tabel dan daftar pustaka. Sebelum mencari paper atau mengedit, sampaikan ringkasan masalah, tujuan/solusi, isi aktual, status bagian, gaya sitasi beserta bukti, dan lokasi yang perlu sumber. Judul hanya titik awal, bukan pengganti pembacaan isi.

Gunakan `paper-research` untuk bukti ilmiah dan `docx-mcp` untuk membaca serta menyunting dokumen yang sudah ada. Pertahankan format dan struktur naskah; jangan membuat ulang DOCX dari Markdown. Ringkasan awal bukan gerbang persetujuan: lanjutkan riset, edit, dan audit bila kebutuhan jelas. Tanya hanya untuk ambiguitas yang menghalangi. Jangan melengkapi bagian kosong atau menulis hasil penelitian hanya karena diminta menambah sitasi.

## Rute audit / check sitasi

Jika user meminta **audit, check, review, validate, verify, cek, periksa, atau validasi sitasi/referensi**, baca [citation-audit.md](references/citation-audit.md). Periksa bukan hanya keberadaan paper/DOI, tetapi apakah **klaim yang diberi sitasi benar-benar didukung oleh sumber persis yang dirujuk**. Telusuri marker → entri daftar pustaka → identitas karya → teks sumber → bukti klaim. Deteksi referensi/metadata yang tidak cocok, salah nomor, angka/kutipan yang tidak ditemukan, dan atribusi hasil paper lain. Jangan menyatakan valid hanya karena topiknya relevan atau metadata `verified`.

Audit/check saja berarti inspeksi dan laporan; jangan mengubah naskah kecuali user juga meminta perbaikan. Jika teks sumber tidak tersedia, hasilnya **belum dapat diverifikasi**, bukan valid dan bukan otomatis halusinasi. Laporkan bukti, lokasi, cakupan pemeriksaan, dan masalah yang belum terselesaikan.

## Rute PDF terhalang bot : baca sebelum menyerah

Jika `find_pdf`/`download_paper` gagal dengan pesan apa pun, termasuk `No usable PDF could be downloaded for this paper.` atau `No usable PDF could be found for this paper.`, **baca [pdf-access.md](references/pdf-access.md)**. Pesan generik itu bukan bukti paper tidak ada dan bukan bukti publisher memblokir. Dilarang mengulang `download_paper` dengan identifier/filename yang sama; satu retry hanya dengan identifier berbeda, lalu wajib coba Zotero `zotero_add_item` dengan `attach_mode: "auto"` dan halaman DOI/publisher di browser nyata. Jangan berhenti atau sekadar menyarankan unduhan manual sebelum fallback itu tercatat. Jika semua jalur wajar habis, laporkan ke user dengan identitas paper, hambatan persis, jalur yang dicoba, usulan judul alternatif terverifikasi, dan status klaim yang belum didukung.

## Aturan verifikasi sumber

1. **Dilarang mengutip dari ingatan.** Sebelum menulis sitasi, panggil alat MCP `paper-research` dan simpan hasilnya. DOI, penulis, tahun, jurnal, dan halaman harus berasal dari tool result.
2. **Jangan mengarang DOI, penulis, atau URL.** Bila tool gagal atau `not_found`, katakan demikian dan minta identifier/user memberi sumber.
3. **Jangan pakai paper berstatus `retracted`.** Jalankan `verify_citation` untuk setiap karya yang akan dikutip.
4. **Bedakan preprint vs artikel terbit.** Record dengan `workType` preprint/`posted-content` wajib diberi label preprint sampai versi jurnal ditemukan.
5. **Simpan bukti verifikasi.** Setiap entri daftar pustaka menyimpan DOI/ID, status verifikasi, dan waktu pengecekan dari tool result.
6. **Jangan sembunyikan peringatan** dari `format_citation` (mis. "no DOI", "preprint", "no year"). Perbaiki dari sumber atau laporkan ke user.
7. **Metadata terverifikasi bukan bukti dukungan klaim.** Cocokkan isi sumber dengan klaim spesifik. Baca teks penuh untuk metode, hasil, angka, dan tabel. Hasil asli penulis tidak diberi sumber eksternal seolah-olah berasal dari paper lain.
8. **Kegagalan unduh bukan ketiadaan sumber.** Jangan menurunkan kualitas bukti hanya karena situs menolak unduhan otomatis; ikuti pdf-access.md dan laporkan hambatan yang tersisa.
9. **Em-dash `—` dilarang keras dalam naskah.** Jangan menulis atau menyisipkannya; ganti dengan tanda baca lain. Saat audit, cari setiap kemunculannya.
10. **Zotero MCP adalah backend sitasi default.** Jangan memakai sitasi dari `paper-research` atau ingatan tanpa opt-out eksplisit user.
11. **Kegagalan unduh generik wajib memicu fallback.** Pesan `No usable PDF could be downloaded/found` tidak boleh diakhiri dengan laporan "publisher memblokir" atau saran unduh manual tanpa mencoba identifier lain, Zotero, dan browser. Dilarang mengulang alat yang sama dengan argumen sama.
12. **Pertahankan metadata DOCX & bedakan sumber vs rancangan sendiri.** Saat menyunting berkas DOCX yang sudah diberi metadata (`author`, judul, properti) atau di-rename pengguna, jaga `docProps/core.xml` tetap utuh. Nyatakan secara eksplisit batas/aturan yang merupakan penetapan operasional perancangan sendiri agar tidak tertukar dengan klaim literatur.

## Akses ke MCP

Server: `paper-research`. Tool yang dipakai: `search_papers`, `get_paper`, `verify_citation`, `format_citation`, `get_citation_graph`, `find_pdf`, `download_paper`.

Di sesi OpenCode biasa, panggil tool tersebut langsung. Jika tools hanya tersedia lewat Code Mode, temukan dengan `search({namespace: "paper-research"})` lalu panggil via `execute` dengan path persis dari hasil pencarian. Jangan menebak nama tool.

Untuk DOCX, temukan juga alat `docx-mcp` dan skema aktualnya (langsung atau lewat skill `docx-mcp` bila tersedia). Buka dokumen dahulu, simpan `document_handle` hasil tool, dan gunakan secara eksplisit pada operasi yang mendukungnya. Ekstraksi Markdown boleh membantu pembacaan tetapi tidak menggantikan inspeksi struktur, tabel, field sitasi, dan format dengan `docx-mcp`.

## Alur kerja

1. **Tentukan kebutuhan.** Untuk DOCX, jalankan analisis naskah di atas dahulu dan simpulkan kebutuhan dari isinya. Tetapkan pertanyaan riset, disiplin, rentang tahun, gaya sitasi, dan target jurnal bila ada. Jangan menanyakan informasi yang sudah tersedia; rentang tahun boleh tidak dibatasi bila tidak ditentukan.
2. **Susun strategi pencarian.** Lihat [workflow.md](workflow.md) untuk pembuatan query, sinonim, filter tahun, dan kriteria inklusi/eksklusi.
3. **Cari.** `search_papers` dengan query per konsep; gunakan `yearFrom`/`yearTo` bila perlu. Dedupe berdasarkan DOI/judul. Perluas korpus dengan `get_citation_graph` jika diperlukan.
4. **Saring.** Baca judul + abstrak untuk menilai relevansi. Untuk tiap shortlist, panggil `get_paper` agar metadata lengkap.
5. **Verifikasi.** `verify_citation` untuk setiap paper yang akan dikutip. Terima hanya `verified`; `caution` perlu pengecekan manual; `retracted` dibuang; `not_found` tidak boleh dikutip.
6. **Ambil Paper.** `find_pdf` untuk mengecek ketersediaan, lalu `download_paper` untuk menyimpan berkas. Gunakan path absolut yang dikembalikan tool. Jika gagal karena bot/challenge atau berkas rusak, ikuti [pdf-access.md](references/pdf-access.md) sebelum memutuskan sumber tidak tersedia. Untuk PDF lokal, gunakan skill `markitdown` untuk mengekstrak teks sebelum menganalisis.
7. **Buku besar sitasi.** Catat tiap sumber di [bibliography-ledger-template.md](references/bibliography-ledger-template.md): Zotero key, citation key, DOI/ID, status verifikasi, waktu pengecekan, dan teks sitasi final. Ikuti [zotero-citations.md](references/zotero-citations.md) kecuali user secara eksplisit meminta tidak memakai Zotero.
8. **Format.** Ambil bentuk in-text dan daftar pustaka dari `zotero_export_bibliography` dengan gaya yang terdeteksi. `format_citation` dari `paper-research` tetap dipakai untuk verifikasi metadata, bukan sebagai pengganti sitasi Zotero ketika aturan Zotero aktif.
9. **Tulis.** Lihat [writing.md](references/writing.md) untuk cara menyisipkan sitasi, menyusun related work, dan menjaga klaim tetap bersesuaian dengan sumber.
10. **Audit akhir.** Cek: setiap in-text citation ada di ledger; tidak ada `retracted`; preprint berlabel; gaya konsisten; daftar pustaka urut sesuai gaya; tidak ada sitasi yang hanya berasal dari ingatan.

## Referensi tambahan

- [zotero-citations.md](references/zotero-citations.md) : wajib untuk semua sitasi kecuali user opt-out; item Zotero, BibTeX, dan format dari `zotero_export_bibliography`
- [pdf-access.md](references/pdf-access.md) : fallback saat situs mendeteksi bot, challenge, atau berkas rusak; kapan berhenti dan bagaimana melaporkan
- [citation-audit.md](references/citation-audit.md) : audit identitas referensi dan kecocokan setiap klaim dengan sumber persis yang dikutip
- [docx-citations.md](references/docx-citations.md) : analisis naskah, peta klaim, deteksi gaya, edit DOCX, dan audit hasil; wajib untuk input DOCX
- [workflow.md](workflow.md) : strategi pencarian, screening, dan kriteria kredibilitas
- [citation-styles.md](references/citation-styles.md) : ringkasan APA 7 / IEEE / Vancouver / BibTeX
- [bibliography-ledger-template.md](references/bibliography-ledger-template.md) : format ledger bukti sitasi
- [writing.md](references/writing.md) : pola paragraf jurnal dan penempatan sitasi
- [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) : prompt siap pakai untuk asisten riset & sitasi
