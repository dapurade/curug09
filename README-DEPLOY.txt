PANDUAN DEPLOY PWA KAS RT 06 / RW 09 KEL. CURUG, KEC. BOJONGSARI, KOTA DEPOK
==============================================================================

Isi Paket:
- index.html      : Aplikasi utama (Mode Warga + Mode Admin RT)
- manifest.json   : Konfigurasi PWA (Chrome PC, Android, iPhone)
- sw.js           : Service Worker untuk caching & installability
- icon-192.png    : Ikon aplikasi 192x192
- icon-512.png    : Ikon aplikasi 512x512

Cara Deploy Gratis (HTTPS agar bisa di-install sebagai PWA):
1. Netlify Drop (paling cepat): buka https://app.netlify.com/drop lalu tarik folder ini.
2. Vercel / GitHub Pages: unggah semua file di folder ini ke repositori lalu aktifkan Pages.

Cara Install di Perangkat Warga:
- Android (Chrome) : Buka link -> ketuk menu (⋮) -> "Tambahkan ke layar utama" / "Install app".
- iPhone (Safari)  : Buka link di Safari -> ketuk tombol Share -> "Add to Home Screen".
- PC (Chrome/Edge) : Buka link -> klik ikon Install di kanan address bar.

Catatan Backend:
Saat ini data tersimpan secara lokal di perangkat (localStorage) + fitur Export/Import Backup JSON & CSV.
Untuk sinkronisasi multi-perangkat secara online (real-time antar HP warga dan pengurus),
Anda dapat menghubungkan fungsi saveState()/loadState() ke Firebase Firestore atau Supabase.
