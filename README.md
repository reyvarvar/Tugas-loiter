# Misi Loiter 200 m Tercepat, Wahana Sayap Tetap

Nama: **Reyhan Diandra Alvaro**  
Tanggal: 6–7 Desember 2026  
Simulator: ArduPlane SITL (Plane), Mission Planner 1.3.83

## Baseline

Baseline asli beberapa kali masuk RTL karena `Fence Breach MAXALT` dan `Fence Breach BOUNDARY`. Untuk mendapatkan waktu pembanding, ketinggian TAKEOFF dan LOITER diturunkan dari 40 ke 35 m dan radius loiter dari 80 ke 60 m. Durasi loiter 480 detik, kecepatan 10,5 m/s, dan batas fence tetap.

| MAXALT | BOUNDARY |
|:---:|:---:|
| ![MAXALT](bukti/baseline/02-breach-maxalt.webp) | ![BOUNDARY](bukti/baseline/03-breach-boundary.webp) |
| Pelanggaran ketinggian. | Pelanggaran batas horizontal. |

Bukti konfigurasi awal: [misi contoh termuat](bukti/baseline/05-plan-asli.webp) dan [konfirmasi parameter](bukti/baseline/06-konfirmasi-param-asli.webp).

## Ringkasan hasil

| Percobaan | ARM–DISARM (s) | Jarak pusat loiter (m) | Alt. maks. (m) | Disarm dari home (m) |
|---|---:|---:|---:|---:|
| 1 | 86,578 | 200,02 | 31,17 | 12,27 |
| 2 | 84,698 | 200,00 | 31,03 | 7,12 |
| 3 | 84,559 | 200,00 | 30,96 | 8,49 |
| **Median** | **84,698** | | | |
| Baseline revisi | 532,818 | | | |
| **Selisih** | **84,10% lebih cepat** | | | |

Saya memilih LOITER_TURNS satu putaran, radius 45 m, kecepatan 13 m/s, dan waypoint pendekatan landing. Ketiga uji selesai tanpa fence breach dan disarm normal.

## Cara mengukur waktu

Waktu dihitung dari `TimeUS` pada DataFlash Log, mulai pesan `Throttle armed` hingga `Auto disarmed` setelah landing. Jadi takeoff, masuk dan keluar loiter, touchdown, serta waktu sebelum disarm ikut dihitung.

| Log | ARM (µs) | DISARM (µs) |
|---|---:|---:|
| Baseline (46) | 44506357 | 577324811 |
| Uji 1 (47) | 117146456 | 203724311 |
| Uji 2 (56) | 41426756 | 126124530 |
| Uji 3 (58) | 34366248 | 118924911 |

Durasi = (DISARM − ARM) / 1.000.000.  
Pengurangan waktu = (1 − 84,698 / 532,818) × 100%.

Bukti waktu baseline: [ARM](bukti/baseline/11-log-arm.webp) dan [DISARM](bukti/baseline/12-log-disarm.webp).

## Isi misi

Home: `-35.3632612, 149.1652304`. Ketinggian relatif terhadap home.

| # | Perintah | Lat, Lon | Alt (m) | Param | Alasan |
|---|---|---|---:|---|---|
| 1 | TAKEOFF | 0, 0 | 20 | Pitch 15° | Naik dengan margin terhadap fence 50 m. |
| 2 | LOITER_TURNS | -35.3614624, 149.1652300 | 20 | 1 putaran, radius 45 m, tangent 1 | Memenuhi satu putaran di titik 200 m dari home. |
| 3 | WAYPOINT | -35.3620341, 149.1655774 | 13 | — | Mengarahkan pesawat ke jalur landing. |
| 4 | LAND | -35.3632610, 149.1652300 | 0 | Param4 1 | Mendarat kembali dekat home. |

## Parameter dan alasannya

| Parameter | Nilai | Satuan | Kenapa |
|---|---:|---|---|
| AIRSPEED_CRUISE | 13 | m/s | Lebih cepat dari baseline 10,5 m/s. |
| WP_LOITER_RAD | 45 | m | Memperpendek lintasan putaran. |
| ROLL_LIMIT_DEG | 30 | ° | Membatasi kemiringan saat belok. |
| WP_RADIUS | 10 | m | Mempertegas pencapaian waypoint pendekatan. |
| FENCE_ENABLE / TYPE / ACTION | 1 / 3 / 1 | — | Fence tetap aktif dengan aksi proteksi. |
| FENCE_RADIUS / ALT_MAX | 350 / 50 | m | Mempertahankan batas baseline. |
| RTL_RADIUS / ALTITUDE | 80 / 40 | m | Mempertahankan setelan RTL baseline. |
| SIM_SPEEDUP | 1 | — | Simulasi berjalan pada kecepatan normal. |

Dengan rumus R = v² / (g × tan(bank)), kecepatan 13 m/s dan bank 30° menghasilkan radius belok teoritis 29,8 m. Radius 45 m memberi margin; lintasan aktual dapat melebar saat masuk atau keluar loiter.

## Percobaan yang gagal

| Yang dicoba | Hasil | Kenapa ditinggalkan |
|---|---|---|
| Baseline asli | MAXALT dan BOUNDARY | Masuk RTL sebelum misi selesai. |
| V1, log 53 dan 54 | 84,498 dan 83,218 s | Home bergeser; titik loiter sekitar 220 m. |
| V1, log 57 | 92,620 s | Forced ARM dan benturan sebelum flare. |

## Screenshot

| Parameter | Track dan ARM |
|:---:|:---:|
| ![Parameter](bukti/01-param.png) | ![Track](bukti/03-track.png) |
| Konfirmasi nilai parameter sebelum ditulis. | Log 47 menunjukkan lintasan loiter, jalur pulang, dan waktu armed. |

![DISARM](bukti/04-log-waktu.png)

Log 47 menunjukkan landing dan auto disarm. Selisih waktu dari ARM adalah 86,578 detik.

Screenshot PLAN V1 belum tersedia. Waktu uji 2 dan 3 dibaca langsung dari BIN 56 dan 58; screenshot pembacaan keduanya belum dilampirkan.

## Cara menjalankan ulang

1. Buka Mission Planner, jalankan Simulation model Plane dari home di atas.
2. Load `missions/wahana.param` di Full Parameter List, lalu Write Params dan periksa nilainya.
3. Pada PLAN, load `missions/wahana.waypoints`, lalu Write WPs dan Read WPs.
4. Pastikan fence aktif dan pusat loiter berjarak 200 m dari home aktual.
5. ARM normal, masuk AUTO, tunggu landing dan auto disarm.
6. Catat waktu dari log dan ulangi tiga kali.

## Batasan dan catatan

Baseline revisi digunakan sebagai pembanding alternatif karena baseline asli gagal; penggunaannya masih perlu konfirmasi pembimbing. Versi build SITL baseline dan V1 berbeda. Hasil hanya untuk SITL. Jika massa wahana berubah, kecepatan stall dan respons belok perlu diuji ulang.

Referensi: [Lembar tugas](https://github.com/sqiftree/trainer-loiter-200/blob/main/docs/TUGAS.md), [ArduPlane](https://ardupilot.org/plane/docs/).
