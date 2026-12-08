# جناح · JANAH — Air Force Arabic

Game shooter vertikal ala *Air Force* dengan pembelajaran bahasa Arab. 20 level, 20 boss, 8 pesawat. Tanpa dependensi, tanpa build.

## Cara main
- **Gerak:** geser mouse / sentuh layar / panah atau WASD. Tembakan otomatis.
- **Belajar Arab:** tangkap bola kata Arab yang cocok dengan arti Indonesia di bagian atas layar. Salah = HP berkurang.
- **P** untuk jeda. Progres tersimpan di browser.

## Deploy ke GitHub + Vercel
1. `git init && git add . && git commit -m "janah"`
2. Buat repo di GitHub, lalu `git remote add origin <url> && git push -u origin main`
3. Buka vercel.com → **Add New Project** → import repo → **Deploy** (Framework: *Other*, tanpa build command).

Atau: `npx vercel --prod`
