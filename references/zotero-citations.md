# Zotero MCP adalah backend sitasi utama

## Aturan utama

Saat skill `paper-research` dipanggil, **semua sitasi harus dibuat, dinamai, dan diformat memakai Zotero MCP**, kecuali user secara eksplisit meminta tidak memakai Zotero. Kalimat seperti "jangan pakai Zotero", "pakai paper-research saja", atau "tanpa Zotero" adalah opt-out yang sah. Tanpa opt-out eksplisit, jangan diam-diam berpindah ke sitasi dari ingatan atau dari `paper-research` MCP saja.

Jika server `zotero` tidak terhubung, atau alatnya mengembalikan error akses, **jangan menganggap ini alasan untuk langsung memakai backend lain**. Laporkan error persisnya, minta user menghubungkan/menjalankan Zotero atau memberikan kredensial, atau minta konfirmasi opt-out eksplisit. Jangan menghasilkan sitasi yang tidak bisa ditelusur ke item Zotero ketika aturan ini aktif.

Temukan alat Zotero memakai discovery Code Mode, misalnya `search({namespace: "zotero"})`, lalu panggil lewat `execute` dengan path persis dari hasil pencarian. Jangan menebak nama alat atau argumen.

## Pembagian peran

| Kebutuhan | Alat yang dipakai |
|---|---|
| Mencari paper di library pengguna | `zotero_search_items`, `zotero_semantic_search`, `zotero_advanced_search`, `zotero_search_by_citation_key`, `zotero_get_collection_items` |
| Identitas sitasi dan BibTeX | `zotero_get_item_metadata` dengan `format: "bibtex"` atau `format: "json"`, `zotero_search_by_citation_key` |
| Teks sitasi dan daftar pustaka sesuai gaya | `zotero_export_bibliography` dengan `style` yang sesuai dan `export_format: "citation"` atau `"bib"` |
| Bukti dari PDF yang tersimpan di Zotero | `zotero_get_item_children`, `zotero_get_item_fulltext`, `zotero_read_pdf_pages`, `zotero_get_pdf_outline`, `zotero_get_page_layout` |
| Menambahkan paper baru ke library | `zotero_write_capabilities`, lalu `zotero_add_item` memakai DOI bila tersedia |
| Verifikasi metadata/retraksi eksternal | `paper-research` MCP: `get_paper`, `verify_citation`, `find_pdf`, `download_paper` |

`paper-research` tetap dipakai untuk pencarian literatur di luar library, resolusi DOI, dan pemeriksaan retraksi. Namun **item yang dikutip harus menjadi item Zotero**. Jika paper ditemukan lewat `paper-research` dan diperlukan sebagai sitasi, tambahkan ke Zotero dengan `zotero_add_item` memakai DOI, lalu ambil sitasi dari item Zotero tersebut. Jika penulisan ke Zotero tidak tersedia, laporkan ke user; jangan memasang sitasi langsung dari `paper-research` tanpa opt-out eksplisit.

## Alur sitasi dengan Zotero

1. **Deteksi gaya naskah** menurut docx-citations.md. Jangan menebak IEEE hanya dari `[1]`.
2. **Cari item di Zotero** dengan judul/penulis/citation key dari klaim. Simpan `item_key` Zotero dan `citation_key` bila ada. Periksa juga item di trash.
3. **Periksa jenis item.** Sitasi yang valid harus merujuk ke item reguler dengan penulis, tahun, dan venue. Jika hasil pencarian hanya berupa attachment PDF mandiri tanpa item induk, `zotero_export_bibliography` akan menghasilkan marker kosong seperti `[1]`. Jangan memakai item tersebut sebagai sitasi. Laporkan ke user dan minta konversi ke item reguler atau tambahkan paper via DOI dengan `zotero_add_item` setelah konfirmasi. Lampiran boleh dibaca sebagai bukti, tetapi bukan identitas sitasi.
4. **Cocokkan klaim dengan isi item.** Untuk metode, angka, tabel, dan gambar, baca PDF item tersebut lewat `zotero_read_pdf_pages` atau `zotero_get_item_fulltext`. Untuk tabel, persamaan, dan gambar, text extraction sering merusak isi; pakai `format: "image"` atau `zotero_get_page_layout` bila tersedia. Catat halaman/section/table/figure.
5. **Verifikasi identitas eksternal** dengan `paper-research` `verify_citation` sebelum menjadikan item pendukung klaim. Status `retracted` dan `not_found` tetap dilarang. Metadata Zotero yang benar bukan bukti bahwa isi paper mendukung klaim.
6. **Ambil bentuk sitasi dari Zotero**, bukan dari ingatan. Gunakan `zotero_export_bibliography` dengan `style` yang sesuai gaya naskah. Untuk gaya numerik, kirim `item_keys` dalam urutan kemunculan pertama dan gunakan hasil `export_format: "citation"` untuk marker. Untuk daftar pustaka, pakai `export_format: "bib"` dengan item keys yang sama. Jangan merangkai `[n]` atau entri referensi sendiri.
7. **Tulis ke DOCX** menurut docx-citations.md, memakai string sitasi hasil Zotero. Pertahankan format dan tanda baca yang dihasilkan Zotero. Jika naskah memakai field sitasi Word/Zotero, jangan menimpa field menjadi teks biasa tanpa keputusan user.
8. **Audit** menurut citation-audit.md, termasuk marker ↔ item Zotero ↔ bukti halaman.

## Penulisan ke Zotero

Sebelum alat yang mengubah library, panggil `zotero_write_capabilities`. Jika tidak ada backend penulisan, laporkan pesan dari tool dan minta user memilih: jalankan `zotero-mcp authorize-local` pada Zotero 10+, berikan `ZOTERO_API_KEY` dan `ZOTERO_LIBRARY_ID`, atau berikan opt-out eksplisit. Jangan mengulang dialog autorisasi dalam loop.

Gunakan `zotero_add_item` dengan DOI sebagai `source` bila tersedia. Biarkan `if_exists: "file"` agar item dengan DOI/arXiv/ISBN/URL sama tidak duplikat. Konfirmasi ke user sebelum penghapusan, penggabungan, dan perubahan massal. Ingat bahwa library pengguna dapat tersinkron ke perangkat lain.

Untuk dokumen standar resmi tanpa DOI (misalnya SNI, ISO, atau peraturan/Permenaker), verifikasi judul resmi, nomor standar, penerbit, dan tahun terbit terlebih dahulu, lalu tambahkan ke Zotero memakai `zotero_add_item` dengan `source_type: "csl_json"`, `"type": "standard"`, dan `attach_mode: "none"`.

Sebelum menyisipkan string hasil `zotero_export_bibliography` ke naskah DOCX, selalu periksa apakah judul asli paper/standar mengandung *em-dash* `—` (U+2014) dan ganti menjadi tanda titik dua (`:`) atau koma agar tetap mematuhi aturan 0 *em-dash*.

## Pencatatan

Simpan di ledger: `Zotero key`, `citation key` bila ada, DOI/ID, status `verify_citation`, `access status`, bukti halaman, dan gaya sitasi yang dipakai. Jika Zotero tidak dipakai karena opt-out eksplisit, catat `citation backend: paper-research` dan alasan opt-out di laporan akhir. Tanpa catatan opt-out, penggunaan backend selain Zotero adalah pelanggaran aturan skill.
