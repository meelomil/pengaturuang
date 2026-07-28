# Kantong Keuangan 💰

Aplikasi manajemen keuangan pribadi dengan AI Konsultan (Artha) berbasis Gemini gratis.

---

## Cara Deploy ke Vercel (Gratis)

### Langkah 1 — Dapat API Key Gemini (Gratis)
1. Buka https://aistudio.google.com
2. Login pakai akun Google
3. Klik **"Get API Key"** → **"Create API Key"**
4. Copy API key-nya (simpan dulu di notepad)

### Langkah 2 — Upload ke GitHub
1. Buat repository baru di GitHub (misal: `kantong-keuangan`)
2. Upload semua file dari folder ini:
   ```
   kantong-keuangan/
   ├── api/
   │   └── chat.js
   ├── public/
   │   └── index.html
   ├── vercel.json
   └── README.md
   ```

### Langkah 3 — Deploy ke Vercel
1. Buka https://vercel.com dan login pakai akun GitHub
2. Klik **"Add New Project"**
3. Pilih repository `kantong-keuangan` → klik **"Import"**
4. Klik **"Deploy"** (biarkan setting default)
5. Tunggu selesai deploy

### Langkah 4 — Pasang API Key Gemini di Vercel
1. Di dashboard Vercel, buka project-mu
2. Klik **Settings** → **Environment Variables**
3. Tambahkan:
   - **Name:** `GEMINI_API_KEY`
   - **Value:** paste API key Gemini-mu
   - **Environment:** centang semua (Production, Preview, Development)
4. Klik **Save**
5. Klik **Deployments** → pilih deployment terakhir → klik **Redeploy**

### Selesai! 🎉
Situsmu sudah live di `https://nama-project.vercel.app`
Fitur AI Konsultan (Artha) sudah bisa dipakai oleh semua user secara gratis.

---

## Catatan
- Gemini free tier: 1500 request/hari — cukup untuk ratusan user
- API key **aman** tersimpan di Vercel, tidak terlihat di kode
- Data keuangan user tetap tersimpan lokal di browser masing-masing
