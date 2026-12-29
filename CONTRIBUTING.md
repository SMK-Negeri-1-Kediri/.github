# Berkontribusi

Terima kasih sudah mau membantu proyek-proyek organisasi GitHub
SMK Negeri 1 Kediri. Panduan ini adalah berkas bawaan organisasi:
repo yang punya `CONTRIBUTING.md` sendiri mengikuti berkasnya sendiri.

## Melaporkan masalah dan mengusulkan fitur

- Pertanyaan umum dan diskusi bukan issue: lihat `SUPPORT.md` dan
  ruang diskusi organisasi; issue hanya untuk bug/usulan yang jelas.
- Gunakan template issue yang tersedia di repo tujuan (repo tanpa
  template sendiri memakai template bawaan organisasi dari repo
  `.github`). Issue kosong dimatikan agar bukti dan peringatan
  privasi di template tidak terlewati.
- Sertakan bukti yang bisa dicek ulang: path file dan nomor baris,
  potongan output perintah, langkah reproduksi, atau hash commit.
- Satu issue untuk satu masalah/tema yang jelas.

## Aturan keamanan dan privasi (wajib)

- **Jangan** mencantumkan secret, token, password, atau kredensial
  apa pun di issue, pull request, atau commit.
- **Jangan** mencantumkan data pribadi siswa/guru, termasuk NISN,
  nilai, nomor telepon pribadi, atau dump database.
- Kerentanan keamanan jangan dilaporkan lewat issue publik; ikuti
  jalur privat di `SECURITY.md` repo tujuan atau organisasi.

## Bila secret/data pribadi sudah terlanjur terposting

Jangan hanya menghapus atau menyuntingnya: riwayat Git, fork, dan
cache bisa tetap menyimpannya. Segera hubungi pengelola lewat jalur
privat di `SECURITY.md`, ganti/rotasi secret yang terekspos, dan
biarkan pengelola mengurus penghapusan data sensitif dari GitHub
bila perlu.

## Pull request

- Jelaskan perubahan dan alasannya, sertakan bukti pengujian
  (output test/build) yang relevan.
- Perubahan kecil dan terfokus lebih mudah ditinjau.
- Pastikan tidak ada berkas yang tidak perlu ikut ter-commit
  (berkas editor/OS, `.env`, hasil build).

## Perilaku

Semua peserta wajib mengikuti `CODE_OF_CONDUCT.md`.
