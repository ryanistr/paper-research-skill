# Sitasi pada naskah DOCX yang sudah ada

## 1. Baca naskah sebelum mencari paper

Baca SKILL.md dan muat skill `docx-mcp` bila tersedia; jika tidak, gunakan alat MCP `docx-mcp` langsung. Temukan skema alat aktual melalui discovery; jangan menebak argumen. Buka file user dengan `open_document`, simpan handle, dan teruskan handle secara eksplisit pada operasi yang mendukungnya. Gunakan handle terpisah untuk dokumen berbeda.

Mulai dari judul yang terlihat di naskah, lalu abstrak dan seluruh isi berurutan: heading, paragraf, tabel, caption, catatan kaki/akhir, dan daftar pustaka. Gunakan alat seperti `get_document_info`, `get_headings`, `get_paragraph`, `get_tables`, serta alat pembacaan lain yang ditemukan. Selesaikan pagination; heading saja bukan pembacaan isi. Judul metadata bisa usang: utamakan judul pada halaman. Nyatakan konten yang belum terbaca, misalnya teks dalam gambar.

Periksa styles, penomoran, field sitasi/bibliografi, bookmark, hyperlink, komentar, dan tracked changes. Jangan menerima/menolak revisi penulis. Bedakan teks aktif dari teks terhapus agar tidak mencari sumber untuk klaim yang telah dibuang. Jalankan audit struktur awal untuk mencatat masalah bawaan.

## 2. Sampaikan ringkasan keadaan naskah

Sebelum riset atau edit, laporkan singkat:

- **Judul dan topik aktual:** objek/populasi, konteks, batas studi, kesesuaian isi dengan judul.
- **Masalah / rumusan masalah:** kebutuhan, kekurangan, atau research gap yang dinyatakan penulis.
- **Tujuan / solusi:** target penelitian dan pendekatan/metode yang diusulkan.
- **Isi aktual:** apa yang sudah dilakukan/ditemukan; bedakan rencana, hasil nyata, dan harapan. Tujuan tidak membuktikan solusi berhasil.
- **Status tiap bagian:** terisi, sebagian, kosong/placeholder, atau tidak dapat dinilai; sertakan alasan dan lokasi. Terisi tidak berarti lengkap secara ilmiah. Jangan menyebut bagian selesai hanya karena heading-nya ada.
- **Gaya sitasi:** hasil deteksi, bukti, dan ketidakpastian.
- **Kebutuhan sumber:** klaim/tabel yang memerlukan sitasi dan lokasi penyisipan.

| Bagian/lokasi | Status | Isi yang tersedia | Kekurangan / kebutuhan sitasi |
|---|---|---|---|
| Heading + paraId / nomor tabel | Terisi / sebagian / kosong / tidak dapat dinilai | Ringkasan aktual | Klaim spesifik atau informasi yang belum ada |

Ini pembaruan kerja, bukan permintaan persetujuan. Lanjutkan bila cukup jelas. Jangan mengisi hasil, pembahasan, atau kesimpulan yang belum ditulis tanpa permintaan user.

## 3. Deteksi gaya dan mekanisme sitasi

Prioritas: instruksi eksplisit user → pedoman jurnal/template yang tersedia → pola konsisten dalam sitasi DAN daftar pustaka.

- `[1]` saja hanya menunjukkan gaya numerik, bukan pasti IEEE; bandingkan format referensi untuk membedakannya dari Vancouver/gaya jurnal lain.
- Author–year belum pasti APA 7. Periksa format nama, tahun, judul, dan venue.
- BibTeX adalah format pertukaran bibliografi, bukan otomatis gaya tampilan di Word.
- Bila gaya tidak ada atau bercampur tanpa pedoman, tanyakan pilihan yang diperlukan; pembacaan dan pemetaan klaim dapat tetap berjalan.
- Pertahankan tipografi marker, konvensi tanda baca, font, spasi, dan indentasi referensi sesuai gaya.

Periksa Word fields, Zotero, Mendeley, EndNote, dan content controls. Jangan meratakan field atau hanya mengubah teks tampilannya. Temukan dukungan tool untuk mempertahankan mekanismenya. Bila tidak didukung, jelaskan batasan dan minta keputusan sebelum konversi ke teks biasa; riset dan peta sumber tetap dapat diselesaikan.

## 4. Petakan klaim → sumber → lokasi

Buat peta sebelum edit:

| Lokasi stabil | Teks klaim / isi tabel | Alasan perlu sumber | Bukti yang dicari | Kandidat/key | Dukungan & tindakan |
|---|---|---|---|---|---|
| Heading + paraId + potongan teks; atau tabel/baris/kolom/caption | Teks aktual | Previous work / angka eksternal / metode / definisi / data adaptasi | Populasi/metode/temuan/angka yang harus cocok | DOI/ID setelah ditemukan | Didukung / sebagian / tidak didukung; posisi sitasi |

Prioritaskan penelitian terdahulu (“Previous works…”, “penelitian sebelumnya…”), perbandingan metode, research gap, fakta/angka eksternal, definisi teknis, metode yang diadopsi, dan tabel/gambar dari sumber lain. Jangan menambahkan sitasi dekoratif pada setiap kalimat. Tujuan penulis, organisasi naskah, dan hasil asli tidak otomatis membutuhkan sumber eksternal. Tidak menemukan paper bukan bukti klaim “belum pernah diteliti”.

Untuk tabel:

- Satu sumber untuk seluruh tabel: sitasi pada caption/catatan sumber sesuai gaya.
- Banyak sumber: petakan per baris/sel atau kolom sumber; perubahan struktur hanya jika diperlukan.
- Data adaptasi: gunakan “Diadaptasi dari …” hanya bila didukung.
- Hasil eksperimen asli: jangan atribusikan angka ke paper lain; sitasi metode/dataset pembanding secara terpisah.
- Asal tidak jelas: tandai belum terselesaikan. Angka mirip pada paper lain tidak membuktikan asal data.

## 5. Riset sesuai kebutuhan klaim

Turunkan query dari masalah, tujuan, metode, dan klaim aktual, bukan judul saja. Ikuti workflow.md untuk pencarian, deduplikasi, metadata, dan verifikasi. Periksa referensi lama dan gunakan kembali yang sesuai sebelum menambah duplikat.

Setiap sumber baru harus lolos `verify_citation` DAN pemeriksaan dukungan isi. Untuk metode, hasil, angka, dan tabel, baca teks penuh; catat halaman/bagian/tabel/gambar. Jika `find_pdf`/`download_paper` gagal dengan pesan apa pun, termasuk `No usable PDF could be downloaded/found`, atau menghasilkan berkas rusak, ikuti pdf-access.md sebelum menyimpulkan sumber tidak tersedia; jangan mengulang argumen yang sama; jangan diam-diam memakai paper pengganti. Jika full text tetap tidak tersedia karena akses sah terbatas atau dukungan hanya sebagian, jangan sisipkan marker seolah seluruh klaim terbukti. Catat sumber/revisi yang diperlukan; jangan diam-diam mengubah makna klaim agar cocok dengan paper.

Sitasi yang disisipkan wajib berasal dari Zotero MCP menurut zotero-citations.md, kecuali user eksplisit meminta tidak memakai Zotero. Cari `item_key` di Zotero, ambil bentuk in-text dan referensi dengan `zotero_export_bibliography` sesuai gaya yang terdeteksi, lalu pakai string tersebut persis di DOCX. Jangan merangkai `[n]`, nama penulis, tahun, atau entri referensi dari ingatan atau dari hasil `format_citation` saja.

Verifikasi juga referensi lama yang dipertahankan. Yang belum terverifikasi dicatat terpisah sebagai masalah lama, bukan sumber terverifikasi. Jangan menghapus karya penulis tanpa penjelasan. Sumber retracted/not_found tidak boleh menjadi dukungan baru; masalah sitasi lama harus terlihat dalam audit.

## 6. Edit dokumen yang sudah dibuka

Gunakan `docx-mcp` untuk edit lokal. Jangan memakai `create_document` atau `create_from_markdown` untuk menggantikan file input.

**Em-dash `—` (U+2014) dilarang keras pada teks yang ditulis/disuntikkan ke naskah.** Sebelum `insert_text`, `replace_text`, `modify_cell`, `add_comment`, `add_footnote`, atau `add_endnote`, periksa string yang akan disisipkan dan ganti `—` dengan koma, titik, titik koma, titik dua, tanda kurung, atau kalimat ulang. Jangan memakai `--` sebagai pengganti gaya. `—` yang sudah ada dalam teks penulis dilaporkan pada audit, bukan dihapus diam-diam saat tugas hanya menambah sitasi. Jika user meminta pembersihan, gunakan edit terarah dan audit ulang.

- Baca ulang paragraf/sel target dan pastikan anchor unik sebelum mengedit.
- Sisipkan marker tepat pada klaim yang didukung, dengan tanda baca sesuai gaya. Satu marker di akhir paragraf multi-klaim sering ambigu.
- Gunakan tracked changes untuk edit teks secara default, pertahankan revisi lama, dan jangan menerima semua changes.
- Pertahankan heading, section breaks, layout, tabel, gambar, persamaan, field, dan format run. Pilih edit terkecil, bukan penggantian paragraf/tabel penuh.
- Perbarui daftar pustaka yang ada; buat bagian baru hanya jika belum ada. Format entri dengan `format_citation`, lalu ikuti styling Word naskah.
- IEEE/gaya numerik: buat pemetaan global sumber → nomor berdasarkan kemunculan pertama, termasuk caption/tabel/catatan sesuai aturan gaya. Gunakan nomor sama untuk sumber berulang. Perbarui marker lama, grup/rentang, dan referensi secara konsisten. Jangan mengganti semua angka atau semua `[n]`: persamaan/data/label bukan sitasi. Gunakan anchor spesifik untuk menghindari penggantian berantai yang salah.
- Author–year: konsistenkan nama/tahun, disambiguasi tahun sama bila perlu, dan urutkan referensi sesuai gaya.
- Marker IEEE `[n]` bukan footnote. Buat catatan kaki asli hanya bila gaya naskah memerlukannya.
- **Kepatuhan tipografi pedoman & template:** periksa ukuran huruf `docDefaults` dan *style* `TeksTabel` pada template/pedoman resmi terlebih dahulu. Jangan memperkecil ukuran huruf isi tabel (mis. ke 9–10 pt) secara sepihak jika pedoman dan template menetapkan 12 pt secara seragam (termasuk tabel di Lampiran).
- **Proteksi metadata pengguna (*in-place*):** bila pengguna sudah mengganti nama berkas atau mengisi metadata (`docProps/core.xml` seperti *author*, judul, tanggal), sunting elemen target secara *in-place* atau pertahankan `docProps/core.xml` secara utuh agar metadata tidak terhapus.
- **Keterbacaan & tata letak tabel/diagram:** hindari rantai `; ; ;` dalam sel tabel (gunakan baris butir `•`), cegah baris total yatim dengan `cantSplit`/`tblHeader`/`keepNext`, dan untuk naskah proposal dengan batas halaman ketat, tempatkan diagram besar serta tabel perbandingan rinci di Lampiran dengan rujukan silang yang jelas.

## 7. Audit dan kirim hasil

Periksa marker ↔ referensi ↔ ledger, dukungan tiap klaim, duplikat sumber, nomor/grup/rentang, serta lokasi tabel. Catat referensi lama yang belum terselesaikan; jangan menyatakan audit bersih bila masih ada masalah.

Jalankan `audit_document` sebelum simpan dan bandingkan dengan audit awal. Validasi footnotes/paraIds bila relevan. Simpan sebagai `<stem>_cited.docx` di direktori proyek/dokumen yang diizinkan, kecuali user meminta lokasi lain atau overwrite. Hindari menimpa output yang sudah ada. Buka ulang hasil dengan handle terpisah dan periksa paragraf berubah, tabel/caption, dan daftar pustaka untuk memastikan edit tersimpan. Audit struktur tidak membuktikan layout visual sama; periksa render bila alat tersedia atau laporkan bahwa visual belum diperiksa.

Simpan ledger dan peta klaim dekat naskah, bukan di folder skill. Laporan akhir: path absolut DOCX dan ledger, gaya yang digunakan, jumlah sumber/lokasi diperbarui, bagian belum lengkap, klaim tanpa sumber, serta batasan verifikasi.
