# Studio Bangalimin

Snapshot aplikasi yang berjalan di Studio Bangalimin, mencakup layanan backend, gateway, aset situs, integrasi MCP, dan render GPU beta.

Direktori `site/` berisi keluaran situs yang sudah dibangun. Kode sumber antarmuka asli yang belum dibundel tidak tersedia dalam paket VPS ini, sehingga snapshot ini bukan proyek sumber React yang dapat dibangun ulang dari awal.

- `backend/`: layanan aplikasi dan integrasi.
- `backend/gpu-beta/`: layanan render GPU untuk pengujian terbatas.
- `site/`: halaman, bundel antarmuka, model, dan aset yang digunakan situs.
- `serve.mjs`: gateway untuk menyajikan situs dan meneruskan permintaan API.

Node.js 22 diperlukan. Dependensi backend untuk metadata dapat dipasang dengan `npm ci --prefix backend/metadata-deps`. Untuk menjalankan layanan diperlukan konfigurasi lingkungan dan data baru; kredensial, lisensi, akun pengguna, media pengguna, dan konfigurasi rahasia tidak disertakan di repository.

Render GPU dan integrasi penyedia eksternal membutuhkan konfigurasi akun masing-masing. Sebelum memasang di server lain, tinjau pengaturan domain, penyimpanan, autentikasi, dan proxy sesuai lingkungan tujuan.
