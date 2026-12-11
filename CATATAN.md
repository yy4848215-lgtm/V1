# DubTake - catatan lanjutan
File: index.html (seluruh app), manifest.webmanifest, sw.js (cache dubtake-v3), icon-192/512.png
Perubahan:
- Tombol "Asli" berhenti di akhir dialog, tidak lompat ke dialog berikutnya (fungsi loop()).
- Visual nada: garis kuning = nada asli, garis cyan = nada take kamu, ditumpuk di gelombang. Nada take disamakan oktafnya dengan asli supaya bentuk intonasi bisa dibandingkan (fungsi takePitch + draw()).
- Latar belakang tetap ada: di bagian yang sudah didubbing, suara asli dimatikan dan diganti jalur latar (suara tengah/frekuensi bicara 100-4500 Hz dibuang, musik & efek stereo/bass/treble dipertahankan). Fungsi gate() + graf audio di initAudio().
- Slider baru di menu Efek: "Latar belakang saat dubbing" dan "Hapus suara karakter asli".
Batas: ini bukan pemisahan AI. Video mono dengan musik di frekuensi bicara akan ikut berkurang.
Rekam suara butuh HTTPS, halaman dibuka langsung (bukan iframe), dan izin mikrofon.
