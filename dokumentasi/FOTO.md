# Daftar Foto

Foto akan **terpasang otomatis** kalau disimpan dengan nama dan folder yang persis seperti di bawah. Tidak perlu mengubah kode. Cukup taruh filenya, commit, lalu push.

- Format: `.jpg`, `.jpeg`, `.png`, atau `.webp`. Nama file **huruf kecil semua**. Foto yang sudah ada di repo sudah diperkecil dan diubah ke `.webp` supaya ringan.
- Foto baru boleh `.jpg` langsung dari HP, tapi sebaiknya kompres dulu (misalnya squoosh.app, pilih format WebP, lebar ±1600 px untuk ruangan dan ±600 px untuk petugas). Foto besar membuat halaman lambat di HP.
- Kalau ada dua file dengan nama sama tapi ekstensi beda (misalnya `lorong.webp` dan `lorong.jpg`), yang dipakai `.webp`. Hapus salah satunya agar tidak membingungkan.

## Foto rumah sakit → `assets/img/rs/`

| Nama file | Dipakai di | Isi foto | Posisi HP |
|---|---|---|---|
| `hero.jpg` | Beranda (latar paling atas) dan Profil RS | Foto gedung atau gerbang RSUD AWS | Mendatar |
| `profil.jpg` | Profil RS (opsional) | Foto lain RSUD AWS. Kalau tidak ada, Profil RS memakai `hero.jpg` | Mendatar |

## Poster edukasi → `assets/img/edukasi/poster/`

Sudah ada: `relaksasi-napas-dalam.webp`, `kompres-dingin.webp`, `kompres-hangat.webp`, `latihan-pernapasan.webp` (1414×2000 px). Poster baru: simpan di folder ini, lalu tambahkan ke halaman yang sesuai (minta bantuan Claude Code).

## Foto Ruang Teratai → `assets/img/teratai/`

| Nama file | Dipakai di | Isi foto | Posisi HP |
|---|---|---|---|
| `hero.jpg` | Beranda Ruang Teratai (opsional) | Foto utama Ruang Teratai. Kalau tidak ada, dipakai `gedung-paviliun` | Mendatar |
| `lorong-1.jpg`, `lorong-2.jpg`, `lorong-3.jpg` | Beranda Ruang Teratai (3 foto berjejer) | Tiga lorong atau tiga sudut berbeda. `lorong-1` kalau belum ada memakai `lorong.jpg` | Tegak lebih baik |
| `lorong.jpg` | Cadangan untuk `lorong-1` | Lorong ruangan, diambil dari ujung lorong | Mendatar |
| `pintu-masuk.jpg` | (cadangan, belum dipakai) | Pintu masuk atau papan nama Ruang Teratai 1 | Mendatar |
| `gedung-paviliun.jpg` | Beranda Ruang Teratai & kartu ruangan | Gedung Ruang Teratai dari luar | Mendatar |
| `nurse-station.jpg` | Galeri | Nurse station, boleh ada perawat sedang bekerja | Tegak |
| `kamar-pasien.jpg` | Galeri | Kamar pasien secara umum | Mendatar atau persegi |
| `kamar-mandi.jpg` | Galeri | Kamar mandi dalam kamar | Persegi |
| `taman.jpg` | Galeri | Taman di area Ruang Teratai | Persegi atau tegak |
| `kamar-kelas-1.jpg` | Fasilitas | Kamar Kelas 1 dari sudut pintu. Kalau tidak ada, dipakai `kamar-pasien` | Mendatar |
| `tempat-sampah.jpg` | Edukasi: memilah sampah | Sudah ada: tiga tempat sampah berlabel | Mendatar |
| `tempat-sampah-2.jpg` (opsional) | Edukasi: memilah sampah | Foto tempat sampah kedua; muncul di bawah foto pertama bila ada | Mendatar |
| `cuci-tangan.jpg` | Fasilitas | Wastafel atau hand rub di depan kamar | Tegak |
| `edukasi-keluarga.jpg` | Edukasi | Papan informasi atau poster pencegahan infeksi | Tegak |
| `struktur-organisasi.png` | Petugas & Struktur | Bagan struktur organisasi (gambar dari RS) | – |
| `jalur-evakuasi.jpg` | Denah | Sudah ada: poster jalur evakuasi resmi. Denah interaktif digambar ulang dari poster ini | – |
| `denah.png` | (tidak dipakai lagi) | Denah resmi dari RS. Begitu file ini ada, denah skematik otomatis diganti. | – |

## Foto petugas Ruang Teratai → `assets/img/teratai/pegawai/`

Satu file per orang, sesuai tabel di bawah. Ekstensi boleh `.jpg` atau `.jpeg` (huruf kecil). Potret tegak.

| Nama file | Nama | Jabatan |
|---|---|---|
| `karu.jpg` | Jemmi Anggraini | Kepala Ruangan (sudah ada) |
| `ccm-01.jpg` | Awal Darmawan | Clinical Case Manager (sudah ada) |
| `katim-01.jpg` | Astuti Widiawati | Ketua Tim (sudah ada) |
| `pp-01.jpg` | Deasy Novianti | Perawat Pelaksana (sudah ada) |
| `pp-02.jpg` | Nani Mariani | Perawat Pelaksana (sudah ada) |
| `pp-03.jpg` | Nina Sultani | Perawat Pelaksana (sudah ada) |
| `pp-04.jpg` | Rista Nurzulita Rima | Perawat Pelaksana (sudah ada) |
| `pp-05.jpg` | Ina Yusmina Zainah | Perawat Pelaksana (sudah ada) |
| `pp-06.jpg` | Hairina | Perawat Pelaksana (sudah ada) |
| `pp-07.jpg` | Firman Aditya | Perawat Pelaksana (sudah ada) |
| `pp-08.jpg` | Maulana | Perawat Pelaksana (sudah ada) |
| `pp-09.jpg` | Ayu Rachmadani | Perawat Pelaksana (sudah ada) |
| `pp-10.jpg` | Maulidaini | Perawat Pelaksana (sudah ada) |
| `pp-11.jpg` | Fera Ayudiati Shinta | Perawat Pelaksana (sudah ada) |
| `pp-12.jpg` | Deby Octa Fitri | Perawat Pelaksana (sudah ada) |
| `pp-13.jpg` | Muhammad Ridho | Perawat Pelaksana (sudah ada) |
| `pp-14.jpg` | Didik | Perawat Pelaksana (sudah ada) |
| `pp-15.jpg` | Agus Imam Kusairi | Perawat Pelaksana (sudah ada) |
| `pp-16.jpg` | Dewi Sobba | Perawat Pelaksana (sudah ada) |
| `pp-17.jpg` | Karina Oktavia | Perawat Pelaksana (sudah ada) |

Kalau ada petugas baru, tambahkan barisnya di `assets/js/data-pegawai.js` dengan nama file berikutnya (misalnya `pp-18`).

## Tips memotret pakai HP

- Ambil foto pagi atau siang dengan lampu ruangan menyala dan tirai dibuka.
- Rapikan dulu: tempat tidur kosong dan rapi, tidak ada barang pribadi atau sampah.
- **Jangan ada wajah pasien** atau data pasien (papan nama, rekam medis) yang terlihat di foto.
- Foto pegawai: latar dinding polos yang sama untuk semua orang, berseragam, posisi setengah badan, HP setinggi mata.
- Pegang HP lurus (jangan miring) dan pakai lensa utama, bukan lensa ultra-wide.
