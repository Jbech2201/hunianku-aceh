# SPEC — HunianKu Aceh (Marketplace Kos & Rumah Sewa)

> Versi marketplace hunian dari brief "HalalExplore Aceh". Stack, batasan data, dan pola kerja dipertahankan; domain diganti dari wisata ke kos dan rumah sewa.
> Status: prototype pembelajaran. **Semua hunian, harga, kontak, dan pemilik adalah data simulasi.**

## 1. Tujuan
1. Membantu pencari hunian di Aceh menemukan, menilai, dan menghitung biaya kos atau rumah sewa sebelum survei.
2. Membantu pemilik atau pengelola hunian mengelola iklan lewat dashboard demo.
3. Menunjukkan alur marketplace end-to-end (cari → simpan → nilai → hitung → ajukan survei) tanpa backend.

Metrik keberhasilan prototype: semua acceptance criteria (§9) lolos lewat pemeriksaan manual di browser.

## 2. Pengguna
| Peran | Kebutuhan utama |
|---|---|
| Pencari hunian (mahasiswa, pekerja, pasangan, keluarga) | Cari menurut wilayah, tipe, harga, dan fasilitas. Nilai hunian. Hitung biaya total. Ajukan survei. |
| Pemilik / pengelola kos | Pasang dan ubah iklan, atur ketersediaan, lihat permintaan survei. |
| Operator platform (peran simulasi) | Mengelola data pemilik dan hunian, mengatur status verifikasi (demo). |

Wisatawan dan UMKM dari brief awal tidak dipakai di versi ini.

## 3. Asumsi & ruang lingkup
- Cakupan wilayah: **Banda Aceh, Aceh Besar, Sabang, Lhokseumawe, Aceh Tengah**. Nama wilayah nyata. Detail hunian fiktif dan belum diverifikasi.
- Tipe hunian: Kos Putri, Kos Putra, Kos Pasutri, Rumah Sewa, Paviliun. Tipe yang tersedia mengikuti konteks lokal, jadi tidak ada "kos campur".
- Satuan harga: Rupiah per bulan. Deposit dinyatakan sebagai kelipatan sewa.
- Tanpa backend, tanpa login. "Pemilik" adalah entitas data, bukan akun.

## 4. Fitur (MVP)
| ID | Fitur | Ringkasan |
|---|---|---|
| F01 | Landing page | Hero, form cari cepat, cara kerja, hunian pilihan, CTA untuk pemilik, statistik dari data. |
| F02 | Katalog | ≥ 12 hunian contoh (prototype: 14) di 5 wilayah dan 5 tipe. |
| F03 | Pencarian | Kata kunci pada nama, daerah, alamat, deskripsi, dan tipe. |
| F04 | Filter | Wilayah, tipe, rentang harga, fasilitas (AND), hanya yang tersedia. |
| F05 | Sorting | Terbaru, harga termurah, harga termahal, luas terbesar, nama A–Z. |
| F06 | Detail hunian | Foto (ilustrasi), deskripsi, fasilitas, aturan, deposit, luas, kapasitas, alamat, pemilik, kontak simulasi. |
| F07 | Peta interaktif | Leaflet + OpenStreetMap (tanpa API key) dengan marker per hunian yang tampil (ikut filter), klik marker membuka detail. Posisi perkiraan. Tautan Google Maps di detail. |
| F08 | Favorit | Simpan atau hapus hunian favorit (localStorage), halaman khusus, badge jumlah. |
| F09 | Rating & ulasan | Pengguna memberi rating bintang 1–5 + ulasan singkat per hunian (localStorage). Muncul rata-rata & jumlah pada kartu dan detail. |
| F10 | Kalkulator biaya | Sewa, durasi, penghuni, deposit, listrik/air, admin, biaya lain → biaya awal, bulanan, total, per orang. Dapat diisi otomatis dari hunian. |
| F11 | Rekomendasi rule-based | Syarat wajib: budget, wilayah, tipe, kapasitas ≥ penghuni, tidak penuh. Skor: +2 per fasilitas cocok, −1 per fasilitas kurang, +1 harga ≤ 80% budget, +1 tersedia. Hasil disertai alasan. |
| F12 | Permintaan survei | Form dari halaman detail (nama, tanggal, penghuni, catatan), tersimpan lokal, status dikelola di dashboard. |
| F13 | Kontak WhatsApp (mode demo) | Dialog pratinjau pesan dan nomor simulasi. Tautan `wa.me/?text=` **tanpa nomor** agar tidak menghubungi orang sungguhan. |
| F14 | Dwibahasa ID/EN | Seluruh UI dan label fasilitas, aturan, tipe. Pilihan bahasa tersimpan. |
| F15 | Dashboard demo CRUD | Hunian, pemilik, dan permintaan survei (ubah status, hapus). Validasi form. Ekspor JSON. Reset data demo. |
| F16 | Penyimpanan lokal | Favorit, rating, survei, data CRUD, bahasa, dan konfigurasi kalkulator di localStorage. |

## 5. Data model
Disimpan sebagai JSON di localStorage dengan prefix `hk_`.

**Hunian** (`hk_listings`)
| Field | Tipe | Catatan |
|---|---|---|
| id | string | `L01`…, atau `L`+uid |
| nama | string | wajib |
| tipe | enum | kosPutri, kosPutra, kosPasutri, rumah, paviliun |
| wilayah | enum | 5 wilayah |
| area | string | kelurahan atau daerah |
| alamat | string | simulasi |
| mapsUrl | string | opsional, harus `https://`. Jika kosong, dibuat otomatis dari kueri pencarian Maps |
| hargaPerBulan | number | > 0 |
| depositBulan | number | kelipatan sewa |
| luasM2 | number | |
| kapasitas | number | ≥ 1 |
| fasilitas | string[] | wifi, ac, kmdalam, kasur, lemari, furnitur, dapur, parkirMotor, parkirMobil, laundry, listrikAir, cctv, mushola |
| aturan | string[] | noSmoking, curfew, noPets, guestLimited, familyOk, marriageProof |
| ketersediaan | enum | tersedia, terbatas, penuh |
| pemilikId | string | FK ke Pemilik |
| deskripsi | string atau {id,en} | |
| imageUrl | string | kosong = ilustrasi SVG otomatis |
| statusVerifikasi | enum | `belum` (default) atau `demo` |
| dibuat | date | untuk sorting "terbaru" |

**Pemilik** (`hk_owners`): id, nama, jenis (perorangan atau badan), kontak (simulasi).
**PermintaanSurvei** (`hk_inq`): id, listingId, nama, tanggalSurvei, jumlahPenghuni, catatan, status (baru, dijadwalkan, selesai, batal), dibuat.
**Favorit** (`hk_fav`): id, itemId, tipeItem, tanggalDitambahkan.
**Rating** (`hk_ratings`): id, listingId, bintang (1–5), nama (opsional), catatan (opsional), dibuat.
**Konfigurasi** (`hk_cfg`): lang, calc {lid, rent, dur, ppl, dep, util, adm, oth}.

Integritas: menghapus hunian ikut membersihkan favorit dan rating. Pemilik yang masih memiliki hunian tidak bisa dihapus.

## 6. Kebijakan data & konten
- Semua harga dan kontak diberi label **"Data simulasi"**. Nomor kontak berpola `0812-0000-000x` dan tidak pernah ditautkan.
- Rating bersifat **simulasi**: dikirim pengguna, disimpan lokal, tidak diverifikasi, dan tidak mencerminkan ulasan nyata.
- Status "Terverifikasi (demo)" selalu berlabel demo. Verifikasi nyata (survei lapangan, bukti kepemilikan) berada di luar prototype.
- Nama wilayah nyata, nama hunian dan pemilik fiktif ("contoh"). Tidak ada data pribadi.
- Tidak ada API key. Peta memakai Leaflet + OpenStreetMap (memerlukan koneksi internet untuk tile); tautan Google Maps dipakai di detail.
- Semua input pengguna di-escape sebelum dirender (mencegah XSS). URL gambar dan Maps divalidasi skemanya.

## 7. Non-functional requirements
| Aspek | Target |
|---|---|
| Deployment | Satu file `index.html` (HTML+CSS+JS), jalan dengan membuka file di browser. Tanpa instalasi. Peta interaktif membutuhkan koneksi internet (tile OpenStreetMap); fitur lain berjalan penuh tanpa jaringan. |
| Performa | Render daftar ≤ 100 hunian terasa instan (< 100 ms). Gambar ilustrasi berupa SVG inline. |
| Responsif | Desktop dan smartphone (breakpoint 860 px dan 480 px). Navigasi dapat di-scroll horizontal di layar kecil. |
| Aksesibilitas | Teks alternatif gambar, label form, kontras warna memadai, Esc menutup modal, `lang` dokumen mengikuti bahasa. |
| Keamanan | Tanpa kredensial. Escape HTML. `rel=noopener` pada tautan eksternal. |
| Privasi | Data hanya di localStorage perangkat. Tidak ada request jaringan oleh aplikasi. |
| Ketahanan | Jika localStorage diblokir, aplikasi memakai memori sementara. |
| Browser | Chrome, Firefox, Safari, dan Edge versi terkini. |

## 8. Risiko & mitigasi
| Risiko | Dampak | Mitigasi |
|---|---|---|
| Data dianggap nyata oleh pengguna | Salah paham, penipuan | Banner demo permanen, label "Data simulasi" di tiap kartu, kontak tidak ditautkan. |
| Klaim verifikasi palsu | Kepercayaan | Status default "Belum diverifikasi", status "demo" berlabel jelas. |
| Data hilang saat cache dibersihkan | Kehilangan favorit dan CRUD | Tombol ekspor JSON. Disebutkan di dashboard. |
| XSS lewat form dashboard | Eksekusi skrip | `esc()` pada semua interpolasi, validasi URL. |
| Kontak WhatsApp menjangkau orang sungguhan | Spam | Nomor simulasi tanpa tautan, `wa.me/?text=` tanpa nomor. |
| Rekomendasi dipersepsikan "AI" | Ekspektasi berlebih | Dilabeli rule-based, skor dan alasan ditampilkan. |
| Estimasi biaya dianggap final | Keputusan keliru | Catatan "estimasi simulasi" pada kalkulator. |
| Peta butuh internet | Tile tidak termuat | Pesan fallback + tetap ada tautan Google Maps. Fitur lain tetap berfungsi. |
| Rating tidak diverifikasi | Dianggap nyata | Label "simulasi" pada rating; tanpa akun, satu browser dapat memberi banyak rating. |
| Tidak ada konsistensi multi-perangkat | Data berbeda per browser | Diterima untuk prototype. Backend ada di roadmap. |

## 9. Out-of-scope
Login dan akun, backend atau database server, pembayaran dan booking dengan uang sungguhan, upload foto, chat real-time, verifikasi dokumen kepemilikan, integrasi Google Maps API, notifikasi email atau push, kontrak sewa digital, kepatuhan hukum perdata sewa-menyewa.

## 10. Acceptance criteria (pemeriksaan manual)
Buka `index.html` di browser. Data awal: 14 hunian, 5 pemilik.

| ID | Kriteria | Langkah → hasil yang diharapkan |
|---|---|---|
| AC-01 | Landing | Halaman Beranda menampilkan banner demo, hero, statistik (14 / 5 / 5), 4 langkah, dan 3 hunian pilihan. |
| AC-02 | Katalog | "Cari Hunian" tanpa filter → 14 kartu, tiap kartu berlabel "Data simulasi". |
| AC-03 | Pencarian | Ketik `iboih` → 1 hasil (Rumah Sewa Iboih Panorama). Ketik `xyz` → pesan "Tidak ada hunian yang cocok". |
| AC-04 | Filter wilayah | Pilih Sabang → 2 hasil. Pilih Aceh Tengah → 2 hasil. |
| AC-05 | Filter tipe | Pilih Rumah Sewa → 4 hasil. Pilih Kos Pasutri → 2 hasil. |
| AC-06 | Filter harga & fasilitas | Harga maks 600.000 → semua kartu ≤ Rp 600.000. Centang AC dan Kamar mandi dalam → hanya hunian yang memiliki keduanya. Centang "Hanya yang tersedia" → hunian berstatus Penuh hilang. |
| AC-07 | Sorting | "Harga termurah" → kartu pertama Kos Putra Indrapuri Hemat (Rp 400.000). "Harga termahal" → Rumah Sewa Iboih Panorama (Rp 3.000.000). |
| AC-08 | Detail | Klik kartu → modal berisi fasilitas, aturan, deposit, luas, alamat, pemilik, kontak berlabel simulasi. Esc menutup modal. |
| AC-09 | Peta & Maps | Peta interaktif menampilkan marker sesuai hasil filter. Klik marker membuka detail. Tombol "Buka di Google Maps" membuka tab baru. |
| AC-10 | Favorit | Klik ♡ → badge Favorit bertambah. Buka "Favorit" → hunian tampil. Muat ulang halaman → favorit tetap. Klik ♥ lagi → hilang. |
| AC-11 | Rating | Buka detail → pilih 5 bintang + nama → kirim → toast sukses. Kartu menampilkan rata-rata & jumlah. Muat ulang → rating tetap. |
| AC-12 | Kalkulator | Pilih "Kos Putra Lampineung Residence" → sewa terisi 850.000, deposit 1×. Atur durasi 6 dan biaya lain 100.000 → total (850.000+100.000)×6 = Rp 5.700.000 dan biaya awal Rp 1.700.000. Muat ulang → input tetap. |
| AC-13 | Rekomendasi | Budget 900.000 + centang WiFi → hasil terurut skor dengan alasan. Budget 100.000 → pesan saran menaikkan budget. |
| AC-14 | Pergantian bahasa | Klik EN → menu, label, tipe, fasilitas, dan deskripsi hunian berganti bahasa Inggris. Muat ulang → tetap EN. |
| AC-15 | Survei | Di detail, isi nama dan tanggal → toast sukses. Dashboard → tab "Permintaan survei" menampilkan entri berstatus Baru. Ubah status → tersimpan. |
| AC-16 | WhatsApp demo | Klik tombol WhatsApp → dialog dengan nomor berlabel simulasi dan pratinjau pesan. Tautan tidak memuat nomor. |
| AC-17 | CRUD hunian | Dashboard → Tambah (nama kosong atau harga 0 ditolak dengan pesan) → isi valid → muncul di daftar dan katalog. Ubah → perubahan tampil. Hapus (konfirmasi) → hilang dari semua tampilan. |
| AC-18 | CRUD pemilik | Tambah pemilik baru. Hapus pemilik yang masih punya hunian → ditolak dengan pesan. |
| AC-19 | Reset & ekspor | "Ekspor JSON" mengunduh berkas. "Reset data demo" → konfirmasi → data kembali 14 hunian, favorit dan survei kosong. |
| AC-20 | Responsif | Lebar 375 px: layout satu kolom, navigasi dapat di-scroll, tidak ada overflow horizontal pada halaman. |
| AC-21 | Keamanan input | Isi nama hunian `<img src=x onerror=alert(1)>` → tampil sebagai teks, tidak dieksekusi. |

Hasil uji otomatis (jsdom) untuk AC-01 s.d. AC-19 dijalankan saat pengembangan prototype. AC-20 dan AC-21 tetap perlu dicek manual di browser nyata.

## 11. Implementation plan per iterasi
| Iterasi | Fokus | Keluaran | Selesai bila |
|---|---|---|---|
| 0 — Fondasi | Struktur file, tema, i18n, state + localStorage, router hash | Kerangka halaman, ganti bahasa | Navigasi dan bahasa berfungsi |
| 1 — Katalog | Seed data, kartu, ilustrasi SVG, detail | Katalog 14 hunian + modal detail | AC-01, 02, 08 |
| 2 — Temuan | Pencarian, filter, sorting, peta SVG, tautan Maps | Halaman Cari lengkap | AC-03 s.d. 07, 09 |
| 3 — Keputusan | Favorit, rating, kalkulator, rekomendasi | 4 alat bantu keputusan | AC-10 s.d. 13 |
| 4 — Konversi | Survei, dialog WhatsApp demo | Alur ajukan survei | AC-15, 16 |
| 5 — Dashboard | CRUD hunian dan pemilik, kelola survei, ekspor, reset, validasi | Dashboard demo | AC-17 s.d. 19 |
| 6 — Penyempurnaan | Responsif, aksesibilitas, uji manual penuh | Prototype siap demo | AC-14, 20, 21 |

**Roadmap pasca-prototype (di luar MVP):** backend + autentikasi pemilik, upload foto, verifikasi hunian oleh operator, ulasan nyata dari penghuni terverifikasi, peta interaktif, notifikasi.
