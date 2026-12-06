# Misi Loiter 200 m Tercepat, Wahana Sayap Tetap

Nama: **Reyhan Diandra Alvaro**  
Tanggal: 6–7 Desember 2026  
Simulator: ArduPlane SITL (Plane), Mission Planner 1.3.83

## Baseline

Baseline aslinya beberapa kali langsung masuk RTL karena kena `Fence Breach MAXALT` sama `Fence Breach BOUNDARY`. Biar tetap dapat waktu pembanding, ketinggian TAKEOFF dan LOITER diturunin dari 40 ke 35 m, terus radius loiternya dari 80 ke 60 m. Durasi loiter 480 detik, kecepatan 10,5 m/s, dan batas fence tetap.

| MAXALT | BOUNDARY |
|:---:|:---:|
| ![MAXALT](bukti/baseline/maxalt.webp) | ![BOUNDARY](bukti/baseline/boundary.webp) |
| Ketinggian lewat batas. | Keluar batas horizontal. |

Bukti konfigurasi awal: [misi contoh termuat](bukti/baseline/plan.webp) dan [konfirmasi parameter](bukti/baseline/param.webp).

## Ringkasan hasil

| Percobaan | ARM–DISARM (s) | Jarak pusat loiter (m) | Alt. maks. (m) | Disarm dari home (m) |
|---|---:|---:|---:|---:|
| 1 | 86,578 | 200,02 | 31,17 | 12,27 |
| 2 | 84,698 | 200,00 | 31,03 | 7,12 |
| 3 | 84,559 | 200,00 | 30,96 | 8,49 |
| **Median** | **84,698** | | | |
| Baseline revisi | 532,818 | | | |
| **Selisih** | **84,10% lebih cepat** | | | |

Di sini saya pakai `LOITER_TURNS` 1 putaran, radius 45 m, kecepatan 13 m/s, sama tambahin waypoint pendekatan buat landing. Ketiga percobaan selesai, nggak ada fence breach dan disarmnya normal.

## Cara mengukur waktu

Waktunya dihitung dari `TimeUS` di DataFlash Log, mulai pesan `Throttle armed` sampai `Auto disarmed` setelah landing. Jadi waktu sebelum takeoff, masuk dan keluar loiter, touchdown, sampai jeda sebelum disarm ikut kehitung semua.

| Log | ARM (µs) | DISARM (µs) |
|---|---:|---:|
| Baseline (46) | 44506357 | 577324811 |
| Uji 1 (47) | 117146456 | 203724311 |
| Uji 2 (56) | 41426756 | 126124530 |
| Uji 3 (58) | 34366248 | 118924911 |

Durasi = (DISARM − ARM) / 1.000.000.  
Pengurangan waktu = (1 − 84,698 / 532,818) × 100%.

Bukti waktu baseline: [ARM](bukti/baseline/arm.webp) dan [DISARM](bukti/baseline/disarm.webp).

## Isi misi

Home: `-35.3632612, 149.1652304`. Ketinggian relatif terhadap home.

| # | Perintah | Lat, Lon | Alt (m) | Param | Alasan |
|---|---|---|---:|---|---|
| 1 | TAKEOFF | 0, 0 | 20 | Pitch 15° | Naik dengan margin dari batas fence 50 m. |
| 2 | LOITER_TURNS | -35.3614624, 149.1652300 | 20 | 1 putaran, radius 45 m, tangent 1 | Memenuhi syarat 1 putaran di titik 200 m dari home. |
| 3 | WAYPOINT | -35.3620341, 149.1655774 | 13 | — | Ngarahin pesawat biar enak masuk jalur landing. |
| 4 | LAND | -35.3632610, 149.1652300 | 0 | Param4 1 | Mendarat balik dekat home. |

## Parameter dan alasannya

| Parameter | Nilai | Satuan | Kenapa |
|---|---:|---|---|
| AIRSPEED_CRUISE | 13 | m/s | Biar lebih cepat dari baseline yang 10,5 m/s. |
| WP_LOITER_RAD | 45 | m | Muter lebih sempit biar lintasannya pendek. |
| ROLL_LIMIT_DEG | 30 | ° | Batasin kemiringan pas belok. |
| WP_RADIUS | 10 | m | Biar pas lewat waypoint pendekatan lebih akurat. |
| FENCE_ENABLE / TYPE / ACTION | 1 / 3 / 1 | — | Fence tetap nyala dan aksi proteksi tetap aktif. |
| FENCE_RADIUS / ALT_MAX | 350 / 50 | m | Batasnya tetap ngikutin baseline. |
| RTL_RADIUS / ALTITUDE | 80 / 40 | m | Setelan RTL tetap ngikutin baseline. |
| SIM_SPEEDUP | 1 | — | Simulasi jalan normal, nggak dicepetin. |

Kalau pakai rumus R = v² / (g × tan(bank)), kecepatan 13 m/s dan bank 30° itu radius belok teoritisnya 29,8 m. Jadi radius 45 m masih ada margin, soalnya lintasan aslinya bisa melebar pas masuk atau keluar loiter.

## Percobaan yang gagal

| Yang dicoba | Hasil | Kenapa ditinggalkan |
|---|---|---|
| Baseline asli | MAXALT dan BOUNDARY | Masuk RTL sebelum misinya kelar. |
| V1, log 53 dan 54 | 84,498 dan 83,218 s | Home-nya geser, jadi titik loiter malah sekitar 220 m. |
| V1, log 57 | 92,620 s | Kena Forced ARM dan sempat nabrak sebelum flare. [Bukti](bukti/gagal57.webp) |

## Screenshot

| Parameter | PLAN V1 |
|:---:|:---:|
| ![Parameter](bukti/01-param.png) | ![PLAN](bukti/02-plan.webp) |
| Cek nilai parameter sebelum di-write. | Empat perintah misi, loiter 1 putaran radius 45 m dan jalur pulang ke home. |

| Uji 1 - ARM dan track | Uji 1 - DISARM |
|:---:|:---:|
| ![ARM 47](bukti/03-track.png) | ![DISARM 47](bukti/04-log-waktu.png) |
| Log 47 nunjukin lintasan dan waktu armed. | Landing dan auto disarm, total 86,578 detik. |

| Uji 2 - ARM | Uji 2 - DISARM |
|:---:|:---:|
| ![ARM 56](bukti/uji2-arm.webp) | ![DISARM 56](bukti/uji2-disarm.webp) |
| ARM pada TimeUS 41426756. | Auto disarm pada TimeUS 126124530, total 84,698 detik. |

| Uji 3 - ARM | Uji 3 - DISARM |
|:---:|:---:|
| ![ARM 58](bukti/uji3-arm.webp) | ![DISARM 58](bukti/uji3-disarm.webp) |
| ARM pada TimeUS 34366248. | Auto disarm pada TimeUS 118924911, total 84,559 detik. |

## Cara menjalankan ulang

1. Buka Mission Planner, jalanin Simulation model Plane dari home di atas.
2. Load `missions/wahana.param` di Full Parameter List, lalu Write Params dan cek lagi nilainya.
3. Di tab PLAN, load `missions/wahana.waypoints`, lalu Write WPs dan Read WPs.
4. Pastiin fence aktif dan pusat loiter berjarak 200 m dari home aktual.
5. ARM normal, masuk AUTO, tunggu landing dan auto disarm.
6. Catat waktu dari log terus ulangi tiga kali.

## Batasan dan catatan

Baseline revisi dipakai buat pembanding alternatif karena baseline asli gagal, penggunaannya masih perlu konfirmasi dulu. Versi build SITL baseline sama V1 juga beda. Hasil ini cuma buat SITL. Kalau massa wahananya berubah, kecepatan stall sama respons beloknya perlu dites ulang.

Referensi: [Lembar tugas](https://github.com/sqiftree/trainer-loiter-200/blob/main/docs/TUGAS.md), [ArduPlane](https://ardupilot.org/plane/docs/).
