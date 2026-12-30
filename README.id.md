<p align="center"><img src="media/banner.jpg" alt="Signal Academy" width="880"></p>

<p align="center"><b>Belajar cara kerja radio dengan memakainya.</b><br>Gim cerita gratis untuk Windows. Bisa dimainkan tanpa internet.<br><sub>13+ · Bimbingan orang tua</sub></p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Unduh untuk Windows</b></a> ·
  <a href="#yang-kamu-lakukan">Yang kamu lakukan</a> ·
  <a href="#lab-sinyal">Lab Sinyal</a> ·
  <a href="#memasang">Memasang</a> ·
  <a href="README.md">English</a>
</p>

<p align="center"><a href="media/teaser_id.mp4"><img src="media/teaser.gif" alt="Tonton teasernya" width="760"></a><br><sub>Klik untuk menonton teaser bersuara (85 detik).</sub></p>

Setiap malam pukul sebelas, seseorang mengirim Morse di 7,777 MHz. Tidak ada yang tahu siapa. Kamu datang dengan feri sore sebagai kadet baru di akademi radio kecil di Pulau Gema, dan pelajaran pertamamu adalah mendengar.

Semua sinyal di ceritanya dihitung seperti sinyal sungguhan: jarak, medan, antena, derau, dan cuaca ikut berpengaruh. Yang kamu pelajari berlaku juga untuk alat sungguhan.

## Yang kamu lakukan

| | |
|---|---|
| **Dengarkan** | Menala penerima, membaca spektrum dan air terjun, menyalin Morse |
| **Lacak** | Mengarahkan antena, mencari pemancar tersembunyi, mengikuti satelit, membaca radar |
| **Uraikan** | Mengubah burst menjadi bit, lalu menjadi pesan. Memecahkan sandi klasik |
| **Pilih sel** | Sel Merah menguji jaringan dengan izin tertulis. Sel Biru menemukan mereka lebih dulu |

Enam semester, 54 modul, siang dan malam, badai yang mematikan repeater, dan satu sinyal hantu.

## Lab Sinyal

Meja kerja tersendiri di layar judul, di luar cerita. Tiap tab punya contoh bawaan, jadi alat radio tidak wajib. Kalau kamu punya **RTL-SDR** atau **HackRF / PortaPack**, sambungkan dan pakai sinyal sungguhan:

- Penerima dengan spektrum, air terjun, rekaman, dan pengenal sinyal
- Pesawat (ADS-B), kapal (AIS), APRS, dan GPS di peta luring
- Gambar SSTV, sensor, dan pengenal radio digital
- Mode Kelas untuk guru: tiap murid mendapat sinyal berbeda, dan nilainya kembali sebagai kode pendek

Yang perlu diketahui:

- **Suara** dari perangkat sungguhan hanya keluar di pita siaran, amatir, dan CB. Suara dan nama pemanggil radio digital tidak dibuka di luar pita amatir.
- **Memancar** hanya bisa lewat HackRF, di pita amatir dan 2,4 GHz, sesudah kamu menekan Pancarkan. Kamu butuh izin amatir radio, dan pancarannya tanggung jawabmu.
- Versi umum ini tidak bisa membuka suara DMR, YSF, NXDN, dan dPMR, karena paten vokodernya mungkin masih berlaku. Jenisnya tetap dikenali. Suara D-STAR dan P25 bisa dibuka di pita amatir.

Panduan untuk guru dan murid: [Panduan Lab Sinyal (PDF)](docs/Panduan_Lab_Sinyal.pdf).

## Memasang

1. Buka [Releases](../../releases/latest) dan unduh `Signal-Academy-0.111.0-setup.exe`.
2. Jalankan. Gimnya dipasang untuk akunmu saja dan tidak butuh hak administrator.
3. Installernya belum bertanda tangan, jadi Windows bisa menampilkan **"Windows protected your PC"**. Pilih **More info → Run anyway**. Kalau komputermu memblokirnya sama sekali, Smart App Control sedang menyala.
4. Gimnya terbuka dalam bahasa Inggris. Gantinya di **Settings › Language**.

Butuh Windows 10 atau 11 64-bit. Internet hanya dipakai saat memasang, dan hanya bila WebView2 belum ada. RTL-SDR butuh driver WinUSB, yang dipasang sekali lewat [Zadig](https://zadig.akeo.ie).

## Lain-lain

- **Gratis,** tanpa akun, iklan, atau pembelian. Untuk 13 tahun ke atas, dengan bimbingan orang tua.
- **Boleh dipakai di kelas,** di komputer sebanyak apa pun.
- **Kode sumbernya tidak ada di sini.** Lihat [LICENSE](LICENSE.md).
- **Menemukan masalah?** [Tulis di Issues](../../issues/new/choose), boleh dalam bahasa Indonesia.

Dibuat oleh Brian Nasywa Rayhan (YG3BSM). Suara penutur dan tokohnya buatan AI, bukan rekaman orang sungguhan. Data peta © kontributor [OpenStreetMap](https://www.openstreetmap.org/copyright).

[Lisensi](LICENSE.md) · [Privasi](PRIVACY.md) · [Perubahan](CHANGELOG.md)
