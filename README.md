# Misi Loiter 200 m Tercepat, Wahana Sayap Tetap

Nama: **[Muhammad Alif Dzakii Ikhsan Sofyan]**
Tanggal: 6 Desember 2026
Simulator: ArduPlane SITL (V4.8.0-dev, build d0846bf0), Mission Planner 1.3.83 (build 1.3.9384.38258)

> Tanda **[ISI: ...]** berarti angka itu belum ada karena belum dijalankan. Semua angka lain berasal dari run yang benar-benar saya jalankan.

## Ringkasan hasil

| Percobaan | Waktu armed sampai disarmed (detik) |
|-----------|--------------------------------------|
| 1 | 78 (dari pesan Messages, resolusi 1 detik) |
| 2 | **[ISI]** |
| 3 | **[ISI]** |
| **Median** | **[ISI]** |
| Patokan repo contoh (`contoh/baseline.*`) | **[ISI: median 3 run baseline]** |
| Selisih | **[ISI]** persen lebih cepat |

Pilihan akhir: loiter berbasis putaran (`NAV_LOITER_TURNS`, 1 putaran) menggantikan loiter berbasis waktu 480 detik, ketinggian misi 25 m, kecepatan jelajah 15 m/s, dan radius loiter 60 m. Loiter 480 detik di baseline habis hampir semuanya untuk berputar, padahal syaratnya hanya satu putaran. Pada run pertama yang sah, fase loiter tetap yang terbesar (48 dari 78 detik), jadi percobaan berikutnya diarahkan ke radius dan cara keluar dari lingkaran.

**[ISI: satu kalimat final setelah 3 run sah dan data baseline tersedia.]**

## Cara mengukur waktu

Angka 78 detik di atas diambil dari tab **Messages** Mission Planner, dari dua baris:

- `4:06:36 PM : Throttle armed`
- `4:07:54 PM : Auto disarmed`

Resolusi pesan hanya 1 detik, jadi angkanya ±1 detik. **[ISI: nilai final dari log DataFlash (selisih `TimeUS` event armed dan disarmed), termasuk screenshot di `bukti/04-log-waktu.png`.]**

Pembagian waktu run pertama yang sah, dari baris Messages yang sama:

| Fase | Mulai | Selesai | Durasi |
|------|-------|---------|--------|
| Armed sampai takeoff complete (25,22 m) | 4:06:36 | 4:06:42 | 6 s |
| Perintah 2: terbang 200 m, loiter, keluar lingkaran | 4:06:42 | 4:07:30 | 48 s |
| Pendekatan mendarat sampai menyentuh tanah | 4:07:30 | 4:07:44 | 14 s |
| Rollout sampai auto disarmed | 4:07:44 | 4:07:54 | 10 s |

Keterangan dari log: sentuhan tanah pada 0,208 m/s ("SIM Hit ground"), dan pesawat berhenti 13,93 m dari titik LAND ("Distance from LAND point").

Screenshot pendukung: `bukti/04-log-waktu.png`.

### Keabsahan run

| Syarat | Status |
|--------|--------|
| Ada pesan "Loiter orbits complete" | Ya (4:07:30) |
| Bukti 1 putaran penuh di track | **[2 jumlah putaran dari `bukti/03-track.png`]** |
| Mendarat dan disarm dalam radius 30 m dari **home** | **[ISI: jarak berhenti dari home, diukur dengan Measure Distance]** |
| Tidak ada pelanggaran fence | Tidak ada pesan fence di Messages run ini |
| Disarm normal setelah menyentuh tanah | Ya ("Auto disarmed", bukan crash) |

## Isi misi

Berkas: `missions/wahana.waypoints` (QGC WPL 110). Semua perintah berframe relatif ke home.

| # | Perintah | Lat, Lon | Alt (m) | Param | Alasan |
|---|----------|----------|---------|-------|--------|
| 0 | Home | -35.363261, 149.165230 | 584 AMSL | | Home bawaan SITL (CMAC). |
| 1 | TAKEOFF (22) | 0, 0 | 25 | pitch 15 | Menanjak dari posisi saat ini. 25 m dipilih agar tanjak dan turun singkat, masih di bawah plafon fence 50 m. |
| 2 | LOITER_TURNS (18) | -35.361476, 149.164961 | 25 | turns 1, radius +1 | Pusat loiter 200,0 m dari home pada azimut 353° (dihitung dari koordinat). Radius bertanda positif berarti searah jarum jam. Ukuran lingkaran ditentukan `WP_LOITER_RAD`, bukan angka ini. |
| 3 | LAND (21) | -35.363082, 149.165203 | 0 | | Titik mendarat digeser 20 m dari home ke arah datangnya pesawat, supaya rollout berhenti di dalam radius 30 m dari home. |

Pengukuran di peta: kursor di waypoint 2 menunjukkan jarak home 200,17 m. Kolom Dist di tabel PLAN (201,5 m) adalah jarak dari titik awal TAKEOFF, bukan dari home.

Tidak ada waypoint lain di antara loiter dan land.

## Parameter dan alasannya

Berkas: `missions/wahana.param` (format `NAMA,NILAI`).

| Parameter | Nilai | Satuan | Kenapa |
|-----------|-------|--------|--------|
| `AIRSPEED_CRUISE` | 15 | m/s | Menempuh 200 m butuh sekitar 13,3 detik per arah. Pada radius 60 m, bank yang dibutuhkan `atan(v²/(g·R))` = `atan(225/(9,81·60))` ≈ 21°, dan satu lap `2πR/v` ≈ 25,1 detik. Kecepatan lebih tinggi mempercepat transit tetapi memperbesar radius pada bank yang sama, jadi nilai ini kompromi. Nilai akhir **[ISI: setelah uji 12/18/20 m/s]**. |
| `WP_LOITER_RAD` | 60 | m | Ini yang menentukan besar lingkaran di AUTO. Percobaan dengan 30 m gagal (lihat bagian percobaan gagal), sehingga saya naikkan ke 60 m, mendekati radius yang benar-benar dicapai pesawat. |
| `ROLL_LIMIT_DEG` | 45 | derajat | Memberi ruang bank besar. Pada 15 m/s dan bank 45°, radius minimum teoretis `v²/(g·tan φ)` ≈ 22,9 m. Faktor beban pada 45° sekitar 1,41, jadi kecepatan stall naik sekitar 19% dibanding terbang lurus. |
| `LAND_DISARMDELAY` | 2 | detik | Disarm otomatis setelah pendaratan selesai. Waktu dihitung sampai DISARMED, jadi penundaan disarm ikut masuk. Nilai default **[ISI: baca di kolom Default Full Parameter List]**. Pada Run 1 yang sah, jarak dari menyentuh tanah ke disarm 10 detik, jadi sisa waktu setelah delay 2 detik kemungkinan dipakai rollout sampai pendaratan terdeteksi selesai (dugaan, belum diuji). |
| `FENCE_ENABLE` | 1 | 0/1 | Pagar aktif. |
| `FENCE_TYPE` | 3 | bitmask | Bit 0 batas ketinggian maksimum dan bit 1 pagar lingkaran, keduanya aktif. |
| `FENCE_ACTION` | 1 | | 1 = RTL saat pelanggaran. Pada Run 1, aksi ini yang menghentikan misi. |
| `FENCE_RADIUS` | 350 | m | Titik terjauh lingkaran loiter ada di sekitar 200 + 60 = 260 m dari home, sehingga ada sisa sekitar 90 m untuk overshoot saat masuk lingkaran. Pada Run 1, nilai 300 terlanggar. |
| `FENCE_ALT_MAX` | 50 | m | Plafon sesuai batas tugas. Misi terbang di 25 m. |
| `RTL_ALTITUDE` | 30 | m | Nilai awal di simulator saya 100 m (terbaca di Full Parameter List), di atas plafon fence 50 m. Kalau fence memicu RTL, pesawat akan menanjak dan melanggar plafon lagi, jadi saya turunkan ke 30 m. |

Catatan teknis: kotak **Loiter Radius** di tab PLAN Mission Planner dapat menimpa `WP_LOITER_RAD` saat Write WPs. Saya menyamakan kotak itu dengan 60 sebelum menulis misi, lalu memeriksa ulang nilai parameternya.

### Pengaruh bobot wahana (analisis, tidak diuji di SITL)

Radius belok `R = v²/(g·tan φ)` tidak memuat massa, jadi pada kecepatan dan bank yang sama radiusnya sama. Massa berpengaruh lewat kecepatan stall. Pesawat yang lebih berat punya kecepatan stall lebih tinggi, dan kecepatan stall saat berbelok naik dengan akar faktor beban `1/cos φ`. Konsekuensinya, `AIRSPEED_CRUISE` harus dinaikkan dan `ROLL_LIMIT_DEG` mungkin harus diturunkan, jadi radius minimum bertambah dan lap lebih lama. Pesawat berat juga menanjak lebih lambat dan rollout-nya lebih panjang, sehingga titik LAND harus digeser lebih jauh dari home. Pesawat yang lebih ringan stall pada kecepatan lebih rendah sehingga bisa berbelok lebih rapat, tetapi lebih terpengaruh angin.

## Percobaan yang gagal

| Yang dicoba | Hasil | Kenapa ditinggalkan |
|-------------|-------|---------------------|
| `WP_LOITER_RAD` 30 m pada 15 m/s, `FENCE_RADIUS` 300 m | Pesan "Circle fence breached" pada 3:52:03 PM, 10 detik setelah masuk perintah loiter. Pesawat RTL dan berputar di atas home, tidak mendarat. Dari track, lingkaran terbang sekitar 55 sampai 60 m (perkiraan dari gambar, bukan pengukuran) dan titik terjauh mendekati 300 m dari home. | Radius 30 m tidak tercapai pada 15 m/s. Bank yang diperlukan untuk 60 m hanya sekitar 21°, jauh di bawah `ROLL_LIMIT_DEG` 45, jadi batas bank bukan penyebab. Dugaan saya `NAVL1_PERIOD` yang membatasi (belum diuji). |
| **[ISI: percobaan berikutnya]** | **[ISI]** | **[ISI]** |
| **[ISI: percobaan berikutnya]** | **[ISI]** | **[ISI]** |

Kebutuhan tugas: minimal tiga baris. Baris 2 dan 3 diisi setelah percobaan dijalankan.

### Rencana percobaan (belum dijalankan)

- Kolom **1=Exit Tangent** di baris LOITER_TURNS diubah ke 1 untuk melihat apakah jumlah lap dan waktu keluar lingkaran berkurang.
- Menurunkan `NAVL1_PERIOD` untuk menguji dugaan di atas.
- Menurunkan `WP_LOITER_RAD` bertahap dari 60 m.
- Menaikkan atau menurunkan `AIRSPEED_CRUISE` (12, 18, 20 m/s).

Setiap run hanya mengubah satu hal supaya sebabnya jelas.

## Screenshot

### 1. Parameter termuat
`bukti/01-param.png`

Caption: **[ISI: daftar parameter non-default yang menampilkan kesepuluh nilai di `wahana.param`, setelah Write Params dan Refresh Params, dengan koneksi SITL (ArduPlane V4.8.0-dev) terlihat di judul jendela.]**

### 2. Rencana misi di peta
`bukti/02-plan.png`

Caption: Tiga perintah misi di tab PLAN: TAKEOFF ke 25 m, LOITER_TURNS 1 putaran di 25 m, dan LAND di 0 m. Kursor di waypoint 2 menunjukkan jarak home 200,17 m pada azimut 353°. Titik LAND berjarak sekitar 20 m dari home ke arah datang. Lingkaran putus-putus di sekitar home adalah WP Radius 30 m, bukan lingkaran loiter. Ukuran lingkaran loiter yang sebenarnya dibuktikan di track.

### 3. Track saat terbang
`bukti/03-track.png`

Caption: **[ISI: setelah run sah dan track bersih. Jelaskan jumlah putaran yang terhitung dari track, jalur berangkat dan pulang, dan posisi berhenti pesawat terhadap home.]**

### 4. Pembacaan waktu
`bukti/04-log-waktu.png`

Caption: **[ISI: titik armed, titik disarm, dan selisihnya dari log.]**

## Cara menjalankan ulang

1. Buka Mission Planner, tab SIMULATION, pilih model Plane. Tunggu sampai terhubung dan EKF siap (pesan "EKF3 is using GPS" muncul di Messages).
2. Buka CONFIG, Full Parameter List. Klik Load from file, pilih `missions/wahana.param`, lalu Write Params. Pesawat harus disarm.
3. Klik Refresh Params dan cek bahwa nilai di tabel parameter di atas sudah terbaca balik.
4. Buka tab PLAN. Ubah kotak **Loiter Radius** jadi 60. Klik Load File, pilih `missions/wahana.waypoints`, lalu Write dan Read. Tabel harus berisi TAKEOFF, LOITER_TURNS, dan LAND (kolom param ke-4 pada baris LAND bernilai 0).
5. Cek lagi `WP_LOITER_RAD` di Full Parameter List masih 60.
6. Buka tab DATA. Klik kanan peta, lalu Clear Track.
7. Arm, lalu ganti mode ke AUTO secepat mungkin (pada Run 1 yang sah jedanya 1 detik).
8. Tunggu sampai pesawat mendarat dan disarm sendiri. Jangan menutup Mission Planner.
9. Sebelum run berikutnya, klik Restart Mission atau Write WPs ulang. Kalau tidak, arm ditolak dengan pesan "PreArm: In landing sequence".
10. Ulangi 3 kali dan laporkan median.

## Batasan dan catatan

- Hanya satu run yang sah yang sudah diukur. Tabel hasil menunggu dua run lagi dan data baseline.
- Waktu 78 detik berasal dari pesan Messages dengan resolusi 1 detik. Nilai final harus dari log.
- Radius lingkaran yang dilaporkan (sekitar 55 sampai 60 m) adalah perkiraan dari gambar, bukan pengukuran.
- Arah hadap saat lepas landas di simulator saya 0° (pesan log "Autoland direction= 0"), sedangkan titik loiter ada di azimut 353°. Selisih 7° ini menyebabkan lengkung kecil di jalur berangkat.
- Hasil ini hanya berlaku untuk model Plane bawaan SITL tanpa angin yang saya atur. **[ISI: nilai `SIM_WIND_SPD` dan `SIM_WIND_TURB`.]** Wahana lain dengan bobot atau sayap berbeda akan menghasilkan radius, kecepatan stall, dan rollout yang berbeda (lihat analisis bobot di atas).

## Referensi

- ArduPilot Plane docs: halaman Loiter Mode dan Navigation Tuning (`ardupilot.org/plane/docs/`), untuk hubungan `WP_LOITER_RAD`, `ROLL_LIMIT_DEG`, dan `NAVL1_PERIOD`.
- Forum ArduPilot (`discuss.ardupilot.org`), untuk perilaku radius pada `NAV_LOITER_TURNS` dan `NAV_LOITER_TIME`.
- Lembar tugas `docs/TUGAS.md` dan contoh `contoh/baseline.*`.
