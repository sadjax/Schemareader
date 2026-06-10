# Lokalmart Odoo Schema Bridge

App kecil untuk Vercel yang berfungsi sebagai “mata” sebelum membuat/import XLSX ke Odoo.

## Fungsi utama

1. Test koneksi Odoo via XML-RPC.
2. Scan field asli dari model Odoo.
3. Audit XLSX sebelum import agar kelihatan kolom mana yang tidak ada di Odoo.
4. Generate AI Context JSON untuk ditempel ke ChatGPT.

## Cara pakai cepat

1. Upload semua file/folder ini ke repo GitHub baru atau repo Studio.
2. Deploy ke Vercel.
3. Buka URL Vercel.
4. Isi URL Odoo, database, user, dan API key/password.
5. Klik **Scan model**.
6. Upload XLSX dan klik **Audit XLSX**.
7. Klik **Generate konteks untuk ChatGPT**, lalu copy hasilnya ke chat.

## Kenapa single API function?

File API hanya `api/bridge.js` agar aman dari batas Vercel Serverless Functions. Semua action dikirim ke endpoint yang sama:

```http
POST /api/bridge
```

Payload contoh:

```json
{
  "action": "schema-scan",
  "connection": {
    "url": "https://contoh.odoo.com",
    "db": "nama_db",
    "username": "email@contoh.com",
    "password": "api_key_atau_password"
  },
  "models": "project.project,project.task,project.task.type,project.milestone"
}
```

## Catatan keamanan

- App ini tidak menyimpan credential Odoo di server.
- Tombol simpan di UI hanya menyimpan URL, DB, dan username di browser. Password/API key tidak disimpan.
- Untuk produksi, sebaiknya pasang proteksi tambahan seperti Vercel password protection, basic auth, atau akses internal saja.

## File penting

- `public/index.html` — UI utama.
- `api/bridge.js` — semua API action.
- `package.json` — dependency `xmlrpc` dan `xlsx`.
- `vercel.json` — routing dan durasi function.
