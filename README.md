## Setup Lokal (SIAP TK)

1. **Clone & install dependency**
   git clone https://github.com/AuraRamadhani/CapstoneSiapTK.git
   cd CapstoneSiapTK
   npm install

2. **Copy environment file**
   Salin `.env.example` lalu ubah namanya jadi `.env` (tidak perlu edit apa-apa selama pakai default XAMPP: user `root`, tanpa password, port `3306`).

3. **Siapkan database di XAMPP**
   - Nyalakan **MySQL** di XAMPP Control Panel.
   - Buka `http://localhost/phpmyadmin` dan buat database kosong bernama **`siaptk`**.

4. **Sinkronkan skema & isi data awal**
   npx prisma7 db push
   npx prisma7 generate
   node prisma/seed-akun.mjs
   node prisma/seed-demo.mjs

5. **Jalankan aplikasi**
   npm run dev
