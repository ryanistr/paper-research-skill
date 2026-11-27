# Audit kecocokan klaim dan sumber

Gunakan untuk audit/check/review/verify/validate/cek/periksa/validasi sitasi atau daftar pustaka. Tujuannya membuktikan bahwa rujukan nyata, metadata benar, dan klaim memang berasal dari sumber yang dirujuk:bukan sekadar paper bertopik serupa.

## Ruang lingkup dan pembacaan

Audit saja bersifat read-only terhadap naskah. Buat laporan/ledger terpisah; jangan menambah komentar Word, mengganti referensi, atau mengoreksi klaim kecuali user meminta perbaikan. Untuk DOCX, muat `docx-mcp` dan ikuti tahap pembacaan/analisis dalam docx-citations.md, tanpa tahap edit. Periksa seluruh naskah untuk audit umum; jika user membatasi bagian, nyatakan batasnya.

Inventarisasi setiap kemunculan sitasi, termasuk grup/rentang, caption, tabel, footnotes, dan lampiran. Bedakan teks aktif dari revisi terhapus. Ambil klaim lengkap beserta konteksnya, bukan marker saja. Satu referensi dapat mendukung klaim A tetapi tidak mendukung klaim B; audit setiap hubungan klaim–sumber, bukan satu verdict per paper.

## Pemeriksaan em-dash (wajib)

Pindai seluruh naskah yang diaudit untuk karakter U+2014 EM DASH (`—`), termasuk heading, abstrak, isi, caption, teks tabel, catatan kaki/akhir, daftar pustaka, dan teks sitasi/comment. Catat jumlah dan lokasi persisnya. Bedakan `—` yang sudah ada dari naskah penulis dengan `—` yang disisipkan oleh agen; keduanya tetap dilaporkan. Jangan diam-diam mengubah teks penulis pada audit read-only. Jika user meminta perbaikan, ganti dengan koma, titik, titik koma, titik dua, tanda kurung, atau susunan ulang kalimat. Untuk kutipan langsung, pilih potongan lain atau laporkan ke user, jangan menyunting kutipan secara diam-diam. Jangan menghasilkan laporan audit yang memakai `—` sebagai ganti kata atau tanda baca lain.

## Rantai pemeriksaan wajib

1. **Marker → referensi:** pastikan nomor/nama/tahun menunjuk entri yang tepat. Cari marker tanpa entri, entri tidak dikutip, nomor duplikat, rentang salah, dan perubahan urutan yang merusak pemetaan.
2. **Referensi → karya asli:** gunakan `get_paper` dan `verify_citation`; cocokkan judul, seluruh metadata yang tersedia, DOI/ID, penulis, tahun, venue, volume/issue, dan halaman. DOI yang valid tetapi menuju paper berbeda adalah ketidakcocokan, bukan referensi valid. Bedakan versi preprint, artikel terbit, koreksi, dan retraksi. Jika audit dilakukan dengan aturan Zotero aktif, cocokkan marker dengan `item_key`/citation key Zotero dan bandingkan teks sitasi dengan `zotero_export_bibliography`; ketidakcocokan item Zotero adalah temuan tersendiri.
3. **Karya → teks sumber:** ambil sumber persis tersebut melalui `find_pdf`/`download_paper`, ekstrak dengan `markitdown`, dan cocokkan identitas PDF dengan metadata. Jika unduhan terhalang bot/challenge atau berkas rusak, ikuti pdf-access.md untuk mencoba jalur sah lain; jangan memakai paper pengganti sebagai bukti bahwa sitasi asli benar. Catat versi yang dibaca; jika hanya versi lain tersedia, nyatakan keterbatasannya.
4. **Teks sumber → klaim:** temukan bagian yang benar-benar mendukung klaim; simpan kutipan pendek/parafrasa bukti dan halaman tercetak, halaman PDF atau section/table/figure yang jelas. Baca konteks, metode, dan batas hasil. Pencarian kata saja tidak cukup. Abstrak saja tidak mengesahkan detail metode, hasil, angka, atau tabel.
5. **Kekuatan dan atribusi:** cocokkan populasi, kondisi, dataset, ukuran sampel, satuan, persentase, baseline, arah efek, dan ketidakpastian. Bedakan korelasi dari kausalitas, dugaan dari temuan, serta klaim penulis dari hasil yang mereka hanya kutip dari karya lain. Jika sumber hanya merujuk paper lain, tandai sebagai sumber sekunder; jangan menyatakan penelitian itu dilakukan oleh sumber sekunder. Verifikasi sumber primer sebelum merekomendasikan penggantian.

Untuk kutipan langsung, cocokkan kata-kata, konteks, dan lokasi, termasuk elipsis/terjemahan. Untuk tabel adaptasi, periksa nilai, label, unit, asal tiap baris, dan transformasi yang dinyatakan. Untuk grup beberapa sitasi, nilai dukungan masing-masing sumber dan cakupan gabungannya; jangan menganggap semuanya mendukung semua klaim.

## Verdict terpisah

Simpan status metadata persis dari tool (`verified`, `caution`, `retracted`, `not_found`) terpisah dari verdict dukungan:

- **Didukung:** bukti dari sumber persis cocok dengan klaim dan konteksnya.
- **Didukung sebagian / berlebihan:** hanya bagian klaim didukung atau naskah memperluas hasil melampaui sumber.
- **Bertentangan:** sumber menyatakan hasil yang berlawanan; tunjukkan buktinya.
- **Salah sumber / atribusi:** marker menunjuk karya lain atau temuan berasal dari karya lain.
- **Tidak ditemukan dalam teks yang diperiksa:** jelaskan cakupan pembacaan dan bukti pencarian; jangan mengubah cakupan parsial menjadi klaim bahwa sesuatu pasti tidak ada.
- **Belum dapat diverifikasi:** full text tidak tersedia (termasuk hambatan bot/login/paywall), ekstraksi tidak lengkap, metadata konflik, atau tabel/gambar tidak terbaca. Untuk hambatan unduhan, sertakan kelas (`bot_detected` / `genuinely_locked` / `bad_file`), error persis, jalur yang dicoba, dan usulan judul alternatif terverifikasi bila ada.

Jangan melabeli “halusinasi/fabrikasi” hanya karena pencarian gagal. Nyatakan kesalahan yang dapat dibuktikan, misalnya DOI menuju judul berbeda atau kutipan tidak cocok dengan bagian sumber. Klaim “tidak ada halusinasi” tidak boleh digunakan untuk audit parsial atau sumber yang belum terbaca.

## Laporan audit

| Lokasi naskah / marker | Klaim aktual | Referensi & DOI/ID | Status metadata | Bukti dari sumber + lokasi | Verdict dukungan | Tindakan yang disarankan |
|---|---|---|---|---|---|---|

Laporkan jumlah referensi unik, kemunculan sitasi/hubungan klaim–sumber, yang diperiksa, didukung, bermasalah, dan belum terverifikasi. Catat waktu verifikasi dari tool dan versi/path sumber yang dibaca dalam ledger. Utamakan salah sumber, angka/kutipan keliru, dan klaim berlebihan sebelum masalah kosmetik gaya. Sertakan klaim penting tanpa sitasi sebagai kategori terpisah.

Jika user meminta audit sekaligus perbaikan, selesaikan pemetaan bukti terlebih dahulu, lalu lakukan edit terarah menurut docx-citations.md. Jangan mengganti sumber yang salah dengan kandidat yang baru ditemukan tanpa memverifikasi dukungannya. Audit ulang hubungan yang diubah dan konsistensi penomoran/bibliografi setelah perbaikan.
