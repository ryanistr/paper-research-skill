# Workflow: dari pertanyaan riset ke korpus terverifikasi

## 1. Definisikan pertanyaan sebelum mencari

Jika input berupa DOCX, jalankan [alur naskah](references/docx-citations.md) terlebih dahulu: baca judul dan isi, ringkas masalah/tujuan serta status bagian, deteksi gaya, dan buat peta klaim/lokasi. Turunkan query dari kebutuhan bukti tersebut; jangan langsung mencari berdasarkan judul saja.

Tulis satu kalimat: populasi/masalah, objek atau intervensi, luaran, dan disiplin. Lalu buat 3–5 konsep pencarian beserta sinonimnya. Contoh:

- "yeast" → Saccharomyces cerevisiae, budding yeast
- "carbon metabolism" → central carbon metabolism, glycolysis, flux balance
- "aromatic chemicals" → aromatics, terpenoids, polyketides

Jangan menempelkan seluruh pertanyaan riset sebagai satu string keyword; kombinasi Boolean biasanya lebih buruk.

## 2. Susun query

Gunakan `search_papers` untuk tiap konsep (atau beberapa konsep sekaligus bila hasilnya terlalu sempit). Gunakan `yearFrom`/`yearTo` untuk membatasi rentang tahun. Periksa judul dan abstrak sebelum memutuskan relevansi.

Jika menemukan paper kunci, `get_citation_graph` dengan `direction: "citing"` memperluas korpus ke paper yang mengutipnya; `direction: "references"` menelusuri dasar teori/eksperimennya.

## 3. Cari dan catat

- Catat jumlah hasil awal, lalu dedupe berdasarkan DOI, fallback ke judul yang dinormalisasi.
- `search_papers` mengembalikan `count`, `papers`, dan kadang `warnings` bila sebagian katalog tidak merespons. Anggap itu keterbatasan proses, bukan bukti bahwa paper tidak ada.
- Simpan DOI/ID dari tiap kandidat; itu dipakai untuk verifikasi dan ledger.

## 4. Saring

Untuk tiap kandidat, putuskan include/exclude dengan alasan satu baris:

- Include: menjawab pertanyaan, memiliki penulis/tahun/venue yang jelas, tidak retracted.
- Exclude: objek salah, editorial/surat tanpa data, duplikat, preprint tanpa versi terbit (kecuali user menerima preprint), retracted/withdrawn.

Laporkan jumlah: ditemukan → unik → disaring → dimasukkan. Ini membuat review bisa diulang.

## 5. Gerbang kredibilitas (jalankan sebelum setiap sitasi)

1. `verify_citation` → status harus `verified` untuk pemakaian normal.
2. `caution`: hanya satu katalog yang merespons atau terjadi konflik metadata. Selesaikan dengan `get_paper` memakai identifier lain atau tanyakan ke user. Jangan menaikkan ke `verified` diam-diam.
3. `retracted`: buang dari korpus. Simpan catatan audit singkat soal alasan pengeluarannya.
4. `not_found`: jangan dikutip. Periksa kembali ejaan identifier.
5. Cek `workType`: `preprint` / `posted-content` wajib diberi label preprint.
6. Jumlah sitasi hanya sinyal lemah: dipakai untuk triase, bukan bukti validitas.
7. Jangan menyebut jurnal "predatory" atau "peer-reviewed" kecuali ada bukti eksplisit dari hasil tool.

## 6. Isi penuh dan ekstraksi bukti

- `find_pdf` mengecek apakah berkas bisa diambil; `download_paper` menyimpan PDF dan mengembalikan path absolut + SHA-256. Pakai path itu untuk ekstraksi; jangan mengarang nama berkas.
- Setiap kegagalan `find_pdf`/`download_paper`, termasuk pesan generik `No usable PDF could be downloaded/found`, wajib mengikuti [pdf-access.md](references/pdf-access.md). Jangan ulang alat dengan argumen sama; coba satu identifier lain, lalu Zotero `zotero_add_item` dengan `attach_mode: "auto"`, lalu browser nyata. Kegagalan mengunduh tidak boleh langsung berarti paper dibuang, publisher memblokir, atau user disuruh mengunduh manual tanpa fallback.
- Ekstrak teks dengan skill `markitdown`, lalu catat nomor halaman/tabel/gambar saat mengutip hasil spesifik.
- Abstrak bukan paper. Untuk klaim tentang metode atau hasil, baca isi penuhnya. Jika akses benar-benar tertutup, tandai `unverified` dan laporkan alternatif ke user.
- Jika item ada di library Zotero, baca PDF-nya lewat alat Zotero dan pakai halaman/section dari sumber itu. `zotero_get_item_fulltext` dipakai untuk membaca, bukan untuk pencarian; `zotero_read_pdf_pages` dipakai untuk halaman tertentu.

## 7. Sitasi dan daftar pustaka

- Ikuti [zotero-citations.md](references/zotero-citations.md). Setiap sitasi wajib berasal dari item Zotero, dengan `item_key` dan bentuk sitasi dari `zotero_export_bibliography`, kecuali user eksplisit meminta tidak memakai Zotero.
- Paper yang ditemukan lewat `paper-research` tetapi belum ada di Zotero harus ditambahkan dengan `zotero_add_item` (DOI lebih diutamakan) sebelum dipakai sebagai sitasi, bila penulisan diizinkan.
- `paper-research` `verify_citation` tetap dijalankan untuk pemeriksaan metadata dan retraksi. Jangan menganggap metadata Zotero sebagai bukti dukungan klaim.
