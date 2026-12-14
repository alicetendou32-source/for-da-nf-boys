# .devcontainer-devcontainer.
subsitusi linux, someone plis ngakal-ngakalin biar bisa log in IG -Anak gen 9
#hiduplinux

Panduan Membuka Desktop Virtual (noVNC) & Browser di GitHub (AI generated)

1. Buka Link Repository & Jalankan Codespace
• Buka link repository GitHub yang dibagikan (pastikan sudah login ke akun GitHub masing-masing).
• Klik tombol hijau <> Code di bagian kanan atas.
• Pindah ke tab Codespaces, lalu klik tombol hijau Create codespace on main.
2. Tunggu Loading & Instal Browser (Jika Belum Terinstal Otomatis)
• Tunggu sekitar 3–5 menit hingga muncul tampilan editor gelap (VS Code). Jika muncul kotak pertanyaan "Do you trust the authors...", klik tombol biru Yes, I trust the authors.
• Klik area Terminal di bagian bawah, tempel perintah berikut untuk menginstal Google Chrome, lalu tekan Enter:
bash
HOST="dl.google"".com" && wget -q "https://$HOST/linux/direct/google-chrome-stable_current_amd64.deb" && sudo apt-get update && sudo apt-get install -y ./google-chrome-stable_current_amd64.deb && rm google-chrome-stable_current_amd64.deb
Use code with caution.
• Tunggu sekitar 30–60 detik sampai proses selesai dan teks hijau muncul kembali. (Catatan: Jika di repository sudah terinstal Brave secara otomatis, langkah perintah terminal ini bisa dilewati).
3. Buka Layar Desktop (noVNC)
• Di panel bagian bawah (tepat di sebelah tulisan TERMINAL), klik tab PORTS.
• Cari baris dengan angka 6080.
• Arahkan kursor mouse ke link di kolom Forwarded Address, lalu klik ikon bola dunia (Open in Browser) yang muncul di sebelahnya.
• Di tab baru yang terbuka, klik tombol Connect, ketik password vscode, lalu tekan Enter.
4. Buka Google / Browser
• Setelah masuk ke layar desktop kosong, klik kanan di mana saja pada area kosong tersebut.
• Pilih Web Browser (atau arahkan ke Applications -> Web Browsers -> Google Chrome / Brave).
• Jika browser tidak terbuka saat diklik, klik Terminal di menu klik kanan tersebut, ketik google-chrome --no-sandbox (atau brave-browser --no-sandbox), lalu tekan Enter.
5. Wajib Matikan Setelah Selesai
• Setiap akun GitHub gratis punya batas pemakaian sekitar 60 jam per bulan.
• Jika sudah selesai, kembali ke tab VS Code pertama, klik tombol biru Codespaces di pojok kiri paling bawah, lalu pilih Stop Current Codespace.
