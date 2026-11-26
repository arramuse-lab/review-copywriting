# Panduan Visual, Model, Frame, Panah Fitur & Halaman Web Preview

Gunakan panduan ini saat user meminta **foto/visual produk**, **desain ber-frame dengan panah fitur**, **simulasi postingan Facebook**, atau **halaman web review interaktif**.

---

## 1. Sesuaikan Model & Suasana Foto dengan Kategori Produk

Visual pertama (Foto 1) harus membuat pembaca langsung mengenali kategori produk dalam 1 detik saat menggulir feed:

| Kategori Produk | Subjek / Model yang Disarankan | Gaya Pencahayaan & Latar |
|---|---|---|
| **Skincare wajah** | Perempuan/pria Indonesia sesuai target audiens dengan kulit wajah sehat & **glowing (*glass-skin* cerah natural)**, ekspresi hangat, memegang produk di dekat pipi + foto kedua demo aplikasi (mis. pipet melayang 1 cm di atas pipi) | Cahaya jendela pagi terang + pantulan cahaya lembut di tulang pipi, latar meja rias/tirai putih-krem bersih, ruang kosong di kiri-atas & kanan-atas untuk panah fitur |
| **Fashion / aksesoris** | Model sesuai usia & gaya target pembeli dalam aktivitas nyata | Cahaya outdoor/kafe natural, memperlihatkan jatuhnya bahan & potongan |
| **Makanan / minuman** | Close-up tekstur/porsi asli + tangan menyajikan/menikmati | Cahaya samping hangat agar tekstur & warna tampak segar |
| **Gadget / rumah tangga** | Tangan pengguna nyata memakai produk di meja kerja / ruangan asli | Bersih, terang, perlihatkan skala ukuran nyata |

### Aturan Penting Prompt Foto AI
- **Sisakan ruang lega (*negative space*)** di pojok atas dan bawah foto agar frame & panah penunjuk fitur tidak menabrak wajah model atau label kemasan.
- **Sederhanakan teks di label kemasan** saat generate ilustrasi (cukup nama brand utama agar tidak rusak/typo).
- **Kejujuran visual (wajib):** dilarang membuat foto *before-after* palsu buatan AI untuk mengklaim hasil nyata produk. Foto AI hanya untuk ilustrasi/simulasi konsep dan wajib diberi keterangan transparan. Untuk produk asli, utamakan foto asli produk user (atau edit latar belakang dengan mempertahankan kemasan asli).

---

## 2. Desain Frame Editorial & Panah Penunjuk Fitur yang Atraktif

Untuk mengubah foto polos menjadi visual promosi/review yang mencolok di Facebook maupun halaman web, terapkan sistem **Frame + Panah Lengkung**:

### A. Frame Editorial Ganda
1. **Bingkai luar (*outer mat*)**: sudut membulat (`24–26px`), gradasi lembut warna hangat/emas-champagne (atau warna identitas brand).
2. **Bingkai dalam (*inner hairline*)**: garis tipis terang berjarak `10–14px` dari tepi foto.
3. **Ornamen sudut (*corner brackets*)**: 4 siku tipis warna emas/aksen di keempat sudut dalam agar terasa rapi seperti majalah.

### B. Panah Lengkung Fitur (*Curved Callout Arrows*)
- Gunakan **garis lengkung halus (Bezier SVG / Canvas)**, bukan garis lurus kaku.
- Pakai teknik **double-stroke halo**: garis luar putih/krem tebal tipis-transparan (`opacity 0.9`) di bawah garis utama warna aksen (mis. perunggu/emas `#B8763A`) agar panah tetap tajam di atas latar terang maupun gelap.
- Tambahkan **titik target (*target dot*)** dengan cincin lembut tepat di bagian yang ditunjuk (mis. tulang pipi glowing, ujung pipet, botol serum).
- **Kotak teks (*callout pill*)**: kaca buram terang (*frosted ivory* `rgba(255,252,247,0.93)`), teks gelap kontras tinggi, maksimal 3 baris ringkas:
  1. Kicker kecil (2–3 kata, mis. `✦ EFEK DEWY NATURAL`)
  2. Judul tebal (3–4 kata, mis. `Wajah Cerah & Glowing`)
  3. Subteks manfaat singkat (4–6 kata, mis. `Lembap segar, bebas kusam`)
- Batasi **2–3 panah per foto** agar tetap lega dan mudah dibaca di layar HP.

### C. Diagram Anatomi Produk (4 Panah)
Cocok untuk bagian "Bedah Fitur" di halaman web review:
- Foto botol/produk di tengah dalam **frame lengkung (*arch frame*)**.
- 2 kartu fitur di sisi kiri + 2 kartu fitur di sisi kanan dengan panah mengarah ke bagian spesifik produk (pipet/tutup, bahan aktif 1, bahan aktif 2, tekstur/kemasan).
- Sertakan 1 baris **catatan jujur** di bawah diagram (mis. anjuran adaptasi pemula atau cara pakai higienis).

---

## 3. Blueprint Halaman Web Review + Simulasi Facebook

Saat user meminta hasil dalam bentuk **halaman web**, buat file HTML mandiri (*single-file* / siap buka di browser) dengan komponen berikut:

1. **Bar Atas (Sticky):**
   - Switcher 2 tab: **Artikel Web** dan **Simulasi Facebook**.
   - Tombol toggle **`Frame & Panah: ON/OFF`** agar user bisa membandingkan foto ber-frame vs foto bersih.
2. **Tab 1 — Artikel Review Web:**
   - Banner transparansi bila masih mode simulasi/placeholder.
   - **Hero artikel** berisi judul, ringkasan, fakta kunci yang tersedia, dan foto utama sesuai kategori dengan bingkai dan panah fitur.
   - **Diagram Anatomi Fitur (4 Panah)** interaktif.
   - **Demo Pemakaian & Tekstur**: Foto 2 (demo aplikasi ber-frame + panah) + Foto 3 (macro tekstur) + kotak placeholder bukti nyata `[isi: …]`.
   - **Kelebihan & Kekurangan Jujur** (2 kolom seimbang).
   - **Panduan Rutinitas Interaktif** (tab Pagi / Malam / Pemula).
   - **FAQ Akordeon** untuk menjawab keberatan utama pembeli.
   - **Verdict Akhir + CTA Lembut + Disclosure Affiliate**.
3. **Tab 2 — Simulasi Feed Facebook:**
   - Switcher varian **Opsi A (Storytelling / FB Pro / Grup)** vs **Opsi B (Facebook Page / Direct-Sell)**.
   - Sediakan tombol **`Lihat selengkapnya` / `Ringkas`** dengan potongan awal sekitar 150 karakter untuk simulasi.
   - **Grid Album 4 Foto** khas Facebook (1 foto hero besar ber-frame di kiri + 3 foto bertumpuk di kanan) dengan **Lightbox zoom**.
   - Tampilkan kotak **Komentar Pertama** jika brief menempatkan tautan di komentar.
   - Tombol **Salin Caption**, **Salin Komentar Pertama**, dan **Unduh Poster Ber-Frame PNG (`900×1200`)** langsung dari Canvas agar siap diunggah ke Facebook.
