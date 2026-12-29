BALAP MOTOR NUSANTARA — Prototype 3D Career Mode

ISI PROYEK
- index.html: game prototype berbasis Three.js melalui CDN.
- Career Mode: level, koin, dan progres kemenangan.
- Upgrade: mesin, handling, rem, dan ban.
- Kontrol keyboard dan tombol sentuh untuk layar mobile.
- Progres tersimpan di localStorage browser/perangkat.

CARA MENJALANKAN DI KOMPUTER
1. Ekstrak ZIP.
2. Buka folder balap-motor-nusantara.
3. Jalankan server lokal, misalnya VS Code Live Server atau `python -m http.server 8000`.
4. Buka http://localhost:8000
5. Internet diperlukan untuk memuat Three.js dari jsDelivr.

CARA PUBLIKASI GRATIS DENGAN GITHUB PAGES
1. Buat akun di https://github.com/ jika belum punya.
2. Setelah login, pilih New repository.
3. Beri nama repository: balap-motor-nusantara
4. Pilih Public, lalu Create repository.
5. Upload file index.html dan README.txt dari folder proyek (bukan file ZIP-nya).
6. Buka Settings > Pages.
7. Pada Build and deployment, pilih Deploy from a branch.
8. Pilih branch main dan folder /(root), lalu Save.
9. Tunggu proses deployment. Alamat game akan tampil di bagian Pages, biasanya:
   https://USERNAME.github.io/balap-motor-nusantara/

CATATAN PENTING
- Proyek ini single-player Career Mode, bukan multiplayer.
- Belum ada backend, akun pemain, leaderboard online, atau sinkronisasi cloud.
- Penyimpanan progres menggunakan localStorage sehingga terpisah per browser/perangkat.
- Grafis adalah prototype 3D prosedural bergaya stylized, belum fotorealistis.
- Jika game tidak tampil, periksa koneksi internet karena Three.js dimuat dari CDN.
