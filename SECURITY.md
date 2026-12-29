# Kebijakan Keamanan

Berkas ini adalah berkas bawaan organisasi GitHub SMK Negeri 1
Kediri; repo yang punya `SECURITY.md` sendiri mengikuti berkasnya
sendiri.

## Melaporkan kerentanan

**Jangan membuka issue publik untuk kerentanan keamanan.**

Laporkan secara privat ke email publik organisasi:
tkj@smkn1kediri.sch.id

Sertakan:

- repo dan versi/commit yang terdampak,
- langkah reproduksi atau bukti konsep secukupnya,
- dampak yang mungkin terjadi.

Jangan sertakan data pribadi siswa/guru, secret, atau kredensial
asli dalam laporan; samarkan nilai yang sensitif. Jangan mengakses
atau mengubah data orang lain saat membuktikan kerentanan.

## Cakupan

Laporan untuk repo-repo publik organisasi ini diterima. Repo tanpa
rilis: cakupan adalah branch default repo publiknya; repo dengan
rilis wajib punya `SECURITY.md` sendiri yang menyebut versi yang
didukung. Untuk website atau sistem sekolah di luar GitHub, tetap
laporkan ke email di atas dan sebutkan sistemnya agar diteruskan ke
pengelola yang tepat.

Perbaikan dan pengungkapan dikoordinasikan pengelola organisasi;
mohon beri waktu perbaikan sebelum mengumumkan temuan ke publik.
Peneliti beritikad baik yang mengikuti kebijakan ini — tidak
mengakses/mengubah data orang lain, tidak mengganggu layanan, dan
melapor secara privat — tidak akan dituntut atas pengujian yang
wajar untuk membuktikan temuan (safe harbor).

## Bila secret/data pribadi sudah terlanjur terposting

Jangan hanya menghapus atau menyuntingnya: riwayat Git, fork, dan
cache bisa tetap menyimpannya. Segera hubungi pengelola lewat email
di atas dan ganti/rotasi secret yang terekspos; pengelola akan
mengurus penghapusan data sensitif dari GitHub bila perlu.
