# Lancar Speaking (Gemini + ElevenLabs)

## 1. Ambil API key
- Gemini (wajib): buka https://aistudio.google.com/apikey lalu buat key.
- ElevenLabs (boleh dilewati): https://elevenlabs.io/app/developers/api-keys
  Tanpa key ini, website memakai suara bawaan perangkat.

## 2. Pasang di GitHub dan Vercel
1. Ekstrak file zip.
2. Buat repository baru di https://github.com, pilih "uploading an existing file",
   lalu seret SEMUA isi folder (termasuk folder `api`). Commit.
3. Di https://vercel.com pilih Add New > Project, import repository tadi.
4. Di Environment Variables isi:
   - GEMINI_API_KEY = key Gemini kamu
   - ELEVENLABS_API_KEY = key ElevenLabs (opsional)
   - ELEVENLABS_VOICE_ID = ID suara pilihanmu (opsional)
   - GEMINI_MODEL = nama model lain (opsional, bawaan gemini-3.8-flash)
5. Klik Deploy.

Kalau mengubah variabel setelah deploy, lakukan Redeploy.

## Penting
- Jangan tulis API key di dalam file atau mengunggahnya ke GitHub.
- Siapa pun yang tahu alamat website bisa memakai kuota kamu. Sebelum disebar luas,
  pasang batas pemakaian (atau login) dan batas kredit di akun penyedia.
- Kalau ada error, lihat tab Logs di Vercel.
