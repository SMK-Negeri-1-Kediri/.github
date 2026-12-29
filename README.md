# .github — SMK Negeri 1 Kediri

Repo khusus organisasi GitHub **SMK Negeri 1 Kediri**
(https://github.com/SMK-Negeri-1-Kediri). Status: aktif, publik.

## Fungsi repo ini

- [`profile/README.md`](profile/README.md) adalah profil publik yang
  tampil di halaman organisasi GitHub. Ubah berkas itu untuk mengubah
  tampilan profil organisasi; README yang sedang Anda baca ini hanya
  tampil di repo ini.
- Berkas komunitas di akar repo — [`CONTRIBUTING.md`](CONTRIBUTING.md),
  [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), [`SECURITY.md`](SECURITY.md),
  dan [`SUPPORT.md`](SUPPORT.md) — beserta template di
  `.github/ISSUE_TEMPLATE/` dan `.github/PULL_REQUEST_TEMPLATE.md`
  adalah berkas bawaan organisasi: repo lain di organisasi ini yang
  belum punya berkasnya sendiri memakai berkas dari sini. Karena itu
  perubahan di sini berdampak ke banyak repo; tulislah secara umum dan
  jangan merujuk label yang belum tentu ada di repo tujuan.

## Cara mengubah

1. Untuk profil organisasi, sunting `profile/README.md`. Hanya tulis
   fakta yang terverifikasi (nama, tautan, kontak resmi); jangan
   mengarang jurusan, program, atau sejarah sekolah.
2. Untuk berkas bawaan, sunting berkas terkait di akar repo atau
   `.github/`. Ingat dampaknya org-wide seperti di atas.
3. Jangan pernah memasukkan secret, token, kredensial, data pribadi
   siswa/guru, atau dump data ke repo publik ini.
4. CI memakai Woodpecker (`ci.dijoki.in`, berkas `.woodpecker.yaml`)
   yang memeriksa kelengkapan dokumen dan tautan relatif. GitHub
   Actions dimatikan dan tidak dipakai.

## Kontak

- [Website resmi](https://smkn1kediri.sch.id/)
- Email: [tkj@smkn1kediri.sch.id](mailto:tkj@smkn1kediri.sch.id)

## Lisensi

Dokumen dan template di repo ini berlisensi [MIT](LICENSE).
Lisensi itu tidak memberi hak atas nama dan logo SMK Negeri 1 Kediri.
