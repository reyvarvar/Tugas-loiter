# Misi Loiter 200 m Tercepat — ArduPlane SITL

**Nama:** Reyhan Diandra Alvaro  
**Tanggal:** 6–7 Desember 2026  
**Simulator:** Mission Planner 1.3.83, ArduPlane SITL (Plane) 4.8.0-dev

## Baseline

Baseline asli mengalami `Fence Breach MAXALT` dan `Fence Breach BOUNDARY` sehingga masuk RTL. Agar tersedia waktu pembanding, dilakukan revisi kecil: ketinggian TAKEOFF dan LOITER dari 40 m menjadi 35 m, serta `WP_LOITER_RAD` dari 80 m menjadi 60 m. Durasi loiter 480 detik, airspeed 10,5 m/s dan batas fence tetap.

Baseline revisi selesai dalam **532,818 detik**, tanpa fence breach (altitude maksimum 45,14 m; disarm 27,23 m dari home). Waktu ini menjadi pembanding alternatif, menunggu konfirmasi pembimbing.

| Baseline MAXALT | Baseline BOUNDARY | Revisi radius |
|:---:|:---:|:---:|
| ![MAXALT](bukti/baseline/02-breach-maxalt.webp) | ![BOUNDARY](bukti/baseline/03-breach-boundary.webp) | ![Revisi](bukti/baseline/08-revisi-radius.webp) |

[Bukti baseline lengkap](bukti/baseline/)

## Ringkasan hasil

Rancangan V1 dipilih karena konsisten memenuhi ketentuan, dengan satu putaran wajib, radius 45 m, airspeed 13 m/s, dan waypoint pendekatan sebelum landing.

| Uji | ARM–DISARM (s) | Pusat dari home (m) | Alt. maks. (m) | Disarm dari home (m) |
|---|---:|---:|---:|---:|
| 1 (log 47) | 86,578 | 200,02 | 31,17 | 12,27 |
| 2 (log 56) | 84,698 | 200,00 | 31,03 | 7,12 |
| 3 (log 58) | 84,559 | 200,00 | 30,96 | 8,49 |
| **Median** | **84,698** | | | |
| Baseline revisi | 532,818 | | | |
| **Pengurangan waktu** | **84,10%** | | | |

Ketiga percobaan menyelesaikan loiter, melakukan auto disarm normal, dan tidak melanggar fence. Jarak maksimum dari home berturut-turut 320,89 m, 322,12 m dan 322,67 m. Selisih waktu tercepat dan terlambat sekitar 2,02 detik.

## Cara mengukur waktu

Waktu dihitung dari selisih `TimeUS` pesan `Throttle armed` dan `Auto disarmed` pada DataFlash Log, termasuk waktu sebelum AUTO dan setelah touchdown.

| Log | ARM (µs) | DISARM (µs) | Durasi (s) |
|---|---:|---:|---:|
| Baseline revisi 46 | 44506357 | 577324811 | 532,818454 |
| Uji 1 — 47 | 117146456 | 203724311 | 86,577855 |
| Uji 2 — 56 | 41426756 | 126124530 | 84,697774 |
| Uji 3 — 58 | 34366248 | 118924911 | 84,558663 |

`(DISARM - ARM) / 1000000`. Pengurangan waktu = `(1 - median / baseline) × 100%`.

## Isi misi

Home rencana: `-35.3632612, 149.1652304`. Altitude misi relatif terhadap home. File misi dan parameter direkonstruksi dari log V1 uji pertama.

| # | Perintah | Latitude, longitude | Alt (m) | Parameter | Alasan |
|---|---|---|---:|---|---|
| 1 | TAKEOFF | 0, 0 (arah takeoff) | 20 | Pitch 15° | Mencapai altitude misi dengan margin dari batas 50 m. |
| 2 | LOITER_TURNS | -35.3614624, 149.1652300 | 20 | Turns 1; radius +45 m; tangent 1 | Satu putaran wajib searah jarum jam, pusat sekitar 200 m dari home. |
| 3 | WAYPOINT | -35.3620341, 149.1655774 | 13 | — | Mengarahkan jalur keluar dan menurunkan ketinggian sebelum landing. |
| 4 | LAND | -35.3632610, 149.1652300 | 0 | Param4 1 | Kembali dan mendarat di dekat home. |

## Parameter dan alasannya

| Parameter | Nilai | Satuan | Alasan |
|---|---:|---|---|
| AIRSPEED_CRUISE | 13 | m/s | Lebih tinggi dari baseline 10,5 m/s; mempercepat transit tanpa menambah kecepatan berlebihan saat belok. |
| WP_LOITER_RAD | 45 | m | Radius target lebih kecil daripada baseline revisi 60 m; mempersingkat lingkaran. |
| ROLL_LIMIT_DEG | 30 | ° | Membatasi bank; radius teoritis pada 13 m/s sekitar 29,8 m. Target 45 m memberi margin. |
| WP_RADIUS | 10 | m | Membuat pencapaian waypoint pendekatan lebih presisi. |
| FENCE_ENABLE / TYPE / ACTION | 1 / 3 / 1 | — | Fence aktif dengan batas tinggi dan lingkaran; aksi proteksi dipertahankan. |
| FENCE_RADIUS / ALT_MAX | 350 / 50 | m | Batas horizontal dan vertikal tugas/baseline dipertahankan. |
| RTL_RADIUS / ALTITUDE | 80 / 40 | m | Setelan pemulihan tetap seperti baseline. |
| SIM_SPEEDUP | 1 | — | Kecepatan simulasi normal. |

Secara ideal, radius belok adalah `R = v² / (g × tan(bank))`. Dengan 13 m/s dan bank 30°, didapat sekitar 29,8 m; waktu ideal lingkaran 45 m sekitar 21,7 detik. Track nyata dapat melebar karena transisi setelah takeoff, kecepatan aktual, dinamika kontrol dan penyesuaian arah keluar. Saat fase loiter V1, perubahan sudut terhadap pusat sekitar 1,77 putaran termasuk masuk/keluar; bukan berarti radius aktual selalu 45 m.

## Percobaan yang gagal atau tidak dipilih

| Percobaan | Hasil | Alasan |
|---|---|---|
| Baseline asli | MAXALT/BOUNDARY, RTL | Tidak menyelesaikan misi; direvisi sebagai pembanding. |
| V2 (radius -45 m) | 90,238 s; pusat 209,60 m | Lebih lambat dan home bergeser. |
| V3 (pusat digeser ke timur laut) | 82,839 dan 83,400 s; pusat 213,21 m | Lebih cepat tetapi jarak pusat aktual tidak sesuai; tidak dipilih. |
| V1 (log 53 dan 54) | 84,498 dan 83,218 s; pusat sekitar 220 m | Home SITL bergeser; diulang dari home yang benar. |
| V1 (log 57) | 92,620 s | Forced ARM dan benturan sebelum flare; pengujian diulang dengan ARM normal. |

## Bukti pengujian

### Parameter dan rencana misi

| Parameter V1 | Rencana waypoint |
|:---:|:---:|
| ![Parameter](bukti/01-param.png) | ![Rencana waypoint](bukti/02-plan-rekonstruksi.png) |
| Konfirmasi perubahan parameter sebelum penulisan. | Rekonstruksi rencana berdasarkan CMD log 47 (bukan tangkapan layar PLAN). |

### Track dan waktu

| ARM (uji 1) | DISARM (uji 1) |
|:---:|:---:|
| ![ARM 1](bukti/uji1-arm.webp) | ![DISARM 1](bukti/uji1-disarm.webp) |
| TimeUS 117146456; track loiter dan jalur pulang. | TimeUS 203724311; pesan Auto disarmed. |

[Track asli log 47](bukti/03-track.png) · [Disarm normal](bukti/uji1-disarm-normal.webp)

| Uji 1 | Uji 2 | Uji 3 |
|:---:|:---:|:---:|
| ![Analisis 47](bukti/uji1-analisis-log.png) | ![Analisis 56](bukti/uji2-analisis-log.png) | ![Analisis 58](bukti/uji3-analisis-log.png) |
| 86,578 s | 84,698 s | 84,559 s |

Grafik ini dibuat dari posisi POS dan waktu ARM–DISARM yang tercatat dalam masing-masing DataFlash Log, bukan screenshot Mission Planner. Tangkapan layar asli PLAN dan pembacaan waktu uji 56 serta 58 belum tersedia.

[Bukti percobaan home bergeser (53)](bukti/ulang-home-2-disarm.webp) · [Bukti percobaan home bergeser (54)](bukti/ulang-home-3-disarm.webp).

## Cara menjalankan ulang

1. Mulai SITL Plane dari home rencana, bukan dari posisi terakhir setelah landing. Pastikan home aktual sesuai sebelum ARM.
2. Dalam Full Parameter List, load `missions/wahana.param`, Write Params, lalu periksa kembali nilainya.
3. Pada PLAN load `missions/wahana.waypoints`, Write WPs dan Read WPs kembali. Pastikan pusat loiter sekitar 200 m dari home aktual.
4. Tunggu pre-arm checks lulus; ARM normal, pilih AUTO. Tunggu hingga landing dan auto disarm.
5. Simpan screenshot parameter, PLAN, track dan waktu. Periksa log untuk validasi. Ulangi sampai tersedia tiga percobaan sah pada konfigurasi sama.

## Batasan dan catatan

Hasil hanya berlaku untuk model SITL; tidak digunakan langsung pada pesawat nyata. Build baseline `50199ec6` berbeda dari build V1 `aad401c9`; perbandingan waktu menggunakan pembanding alternatif yang menunggu konfirmasi. Perbedaan berat wahana dapat mengubah kecepatan stall, tanggapan kontrol, serta kebutuhan daya, sehingga perlu uji ulang radius dan kecepatan sesuai batas bank. File BIN tidak disertakan sesuai ketentuan repo.

Referensi: [Lembar tugas](https://github.com/sqiftree/trainer-loiter-200/blob/main/docs/TUGAS.md) · [Dokumentasi ArduPlane](https://ardupilot.org/plane/docs/) · [Perintah misi ArduPlane](https://ardupilot.org/plane/docs/common-mavlink-mission-command-messages-mav_cmd.html).
