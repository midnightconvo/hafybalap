# Balap Piksel Cilik

Game balap mobil piksel 2D untuk anak-anak. Cukup buka di browser, tanpa login, tanpa install.

## Cara main

- Pilih mobil (Si Kilat, Si Tangguh, Si Mungil), warna (hijau, hitam, biru muda), dan tempat balapan (Pegunungan, Kalibata City, Sekolah Anak Hebat).
- Tahan **GAS** untuk melaju, **REM** untuk pelan-pelan, **▲ ▼** untuk pindah jalur.
- Salip semua mobil lawan sampai finish untuk jadi **CHAMPION**. Hati-hati, kalau menabrak, permainan selesai.
- Keyboard: panah kanan atau spasi = gas, panah kiri = rem, panah atas/bawah = pindah jalur.
- Di HP, game paling enak dimainkan **landscape** (HP dimiringkan): layar game jadi besar di tengah, tombol ▲ ▼ dan REM di kiri, GAS di kanan. Di Android, game otomatis masuk mode layar penuh saat balapan dimulai.
- Di jalan ada lalu lintas: truk, tronton, mobil box, pikap, minibus, mobil biasa, dan sesekali motor.

## Isi repo

Semua kode game ada di satu file `index.html` (HTML + CSS + JavaScript). Tidak ada server atau database.
Satu-satunya yang dimuat dari internet adalah font dari Google Fonts. Kalau sedang offline, game tetap jalan dengan font cadangan.

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub, misalnya `balap-piksel-cilik`. Untuk akun gratis, repo harus **Public** agar bisa memakai GitHub Pages.
2. Upload `index.html` dan `README.md` ke repo itu (tombol **Add file → Upload files**, lalu **Commit changes**).
3. Buka **Settings → Pages**. Pada **Build and deployment**, pilih **Source: Deploy from a branch**, lalu **Branch: main** dan folder **/(root)**, kemudian **Save**.
4. Tunggu 1–2 menit. Alamat game akan muncul di halaman itu, bentuknya:
   `https://NAMA-AKUN.github.io/balap-piksel-cilik/`

Tips: di HP/tablet, buka alamat itu di browser lalu pilih **Tambahkan ke Layar Utama** supaya anak bisa membukanya seperti aplikasi.
