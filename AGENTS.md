# AGENTS.md — SMK-Negeri-1-Kediri/.github

Panduan untuk agen AI dan pengelola manusia repo khusus organisasi ini.

## Fungsi repo

- `profile/README.md` adalah profil publik organisasi SMK Negeri 1 Kediri.
- Berkas di akar repo (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`,
  `SECURITY.md`, `SUPPORT.md`) dan `.github/ISSUE_TEMPLATE/` serta
  `.github/PULL_REQUEST_TEMPLATE.md` adalah berkas komunitas bawaan
  untuk repo-repo organisasi ini yang belum punya berkasnya sendiri.
  Perubahan di sini berdampak org-wide; tulis secara umum.

## Aturan kerja

- Verifikasi klaim, tautan, dan kontak sebelum mengubahnya; jangan
  mengarang jurusan, program, sejarah, alamat, atau URL. Kontak yang
  sudah publik: website https://smkn1kediri.sch.id/ dan email
  tkj@smkn1kediri.sch.id.
- Jangan pernah memasukkan secret, token, kredensial, data pribadi
  siswa/guru (termasuk NISN dan nilai), atau dump data. Repo ini
  publik.
- Lisensi mengikuti aturan pemilik: repo privat/internal all rights
  reserved, repo publik karya MIT. Lisensi yang sudah ada tidak
  diganti tanpa keputusan pemilik. LICENSE di repo ini tidak
  melisensikan repo organisasi lain, dan nama/logo sekolah tidak ikut
  terlisensi.
- CI hanya Woodpecker (`ci.dijoki.in`, berkas `.woodpecker.yaml`).
  GitHub Actions tetap dimatikan; jangan membuat `.github/workflows/`
  dan jangan menambah ecosystem `github-actions` di Dependabot.
- Template issue bawaan hanya boleh merujuk label yang lazim ada di
  repo tujuan (mis. `bug`, `enhancement`, `documentation`), karena
  label yang tidak ada di repo tujuan tidak akan terpasang.
- Issue wajib berbukti: path file dan baris, output perintah, atau
  hash commit. Klaim tanpa bukti dilabeli kandidat.

## Pemeriksaan sebelum commit

Pipeline Woodpecker memeriksa berkas wajib (termasuk template dan
config), ketiadaan placeholder template bawaan GitHub di profil,
isi LICENSE, ketiadaan `.github/workflows/`, frontmatter template
issue, tautan relatif Markdown (termasuk bentuk `<...>` dan
berjudul), dan newline akhir semua berkas wajib. Batasannya:
tautan gaya referensi dan anchor internal tidak diverifikasi, dan
tautan eksternal tidak dicek. Jalankan pemeriksaan yang sama
secara lokal bila mengubah dokumen.
