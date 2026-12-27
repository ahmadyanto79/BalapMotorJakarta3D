# Balap Motor Jakarta 3D Ultra Pro v3.0 (TB Simatupang - Menteng Atas)

Game balap motor 3D realistis untuk Android dengan rute Jakarta (TB Simatupang, Pasar Minggu, Tugu & Flyover Pancoran, Tebet/Saharjo, JLNT Casablanca, hingga Finish Menteng Atas).

## Peningkatan v3.0
- **Semua Gedung Berjendela Penuh:** 100% sisi gedung menampilkan grid jendela kaca reflektif tajam di siang hari dan menyala hangat di malam hari.
- **Lampu Neon Semua Gedung Menyala di Malam Hari:** Setiap gedung dilengkapi strip neon atap, list neon sudut vertikal, dan papan neon menara Jakarta yang otomatis menyala terang saat malam & hujan.
- **Jalanan Basah & Kota Berkabut Saat Hujan:** Aspal berubah basah mengkilap dengan genangan pantulan cahaya + efek cipratan air ban, sementara kabut tebal (`FogExp2`) dan lapisan kabut melayang menyelimuti gedung-gedung Jakarta.
- **Awan 3D Bergerak Dinamis:** 22 gugusan awan berlapis yang melayang mulus melintasi langit dan berubah warna dari putih cerah, emas senja, gelap malam, hingga mendung tebal saat hujan.
- **Matahari Terlihat & Pantulan Matahari Siang Hari:** Matahari bersinar lengkap dengan korona/halo di langit siang, memantulkan kilau cahaya matahari di aspal jalan, kaca gedung, dan komponen krom kendaraan.
- **Fitur v2.0 Tetap Lengkap:** PBR Krom vs Karat, Celah Gelap AO, Contact Shadow Napak Jalan, Terpal Tembus Matahari, Dual Lighting + Rim Edge, Knalpot Meraung + Backfire, Efek Angin & Jalanan, serta Musik Balapan Dinamis.

## Cara Ekstrak & Push ke GitHub (Termux)
```bash
rm -rf BalapMotorJakarta3D
unzip -o ~/storage/downloads/BalapMotorJakarta3D_UltraPro_v3.zip
cd BalapMotorJakarta3D
git init
git branch -M main
git add .
git commit -m "Upgrade v3.0: Jendela & Neon Semua Gedung, Hujan Basah Berkabut, Awan Bergerak & Pantulan Matahari"
git remote add origin https://ahmadyanto79:TOKEN_GITHUB@github.com/ahmadyanto79/BalapMotorJakarta3D.git
git push -u origin main --force
```
