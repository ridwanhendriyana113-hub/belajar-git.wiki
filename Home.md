Welcome to the belajar-git wiki!

* 1. > 
***
Belajar git dengan ssh
Penggunaan SSH dengan Git memungkinkan Anda berkomunikasi dengan repositori Git jarak jauh (seperti di [GitHub](https://github.com/) atau GitLab) dengan aman, tanpa harus memasukkan nama pengguna dan kata sandi setiap saat. Autentikasi dilakukan menggunakan sepasang kunci kriptografi: sebuah kunci privat (yang disimpan secara aman di komputer Anda) dan sebuah kunci publik (yang dibagikan ke server Git). 
Berikut adalah langkah-langkah untuk mempelajari dan menggunakan Git dengan SSH:
Tahap 1: Membuat pasangan kunci SSH 
Buka terminal atau Git Bash.
Jalankan perintah berikut untuk membuat kunci baru, ganti email_anda@contoh.com dengan alamat email yang Anda gunakan untuk Git:
ssh-keygen -t ed25519 -C "email_anda@contoh.com"
Jika sistem Anda tidak mendukung ed25519, Anda bisa menggunakan rsa:
ssh-keygen -t rsa -b 4096 -C "email_anda@contoh.com"
Tekan Enter saat diminta untuk memilih lokasi penyimpanan (gunakan lokasi default) dan frasa sandi (Anda bisa membiarkannya kosong untuk kemudahan, meskipun frasa sandi menambah keamanan).
Verifikasi pembuatan kunci. Anda akan melihat keluaran yang mengonfirmasi bahwa kunci telah dibuat. Kunci publik akan berada di file dengan akhiran .pub. 
Tahap 2: Menambahkan kunci publik ke akun Git
Salin kunci publik Anda ke papan klip. Gunakan perintah berikut:
Di Windows (menggunakan PowerShell):
cat ~/.ssh/id_ed25519.pub | clip
Di macOS atau Linux:
cat ~/.ssh/id_ed25519.pub lalu salin output-nya secara manual.
Masuk ke akun Git Anda (misalnya, GitHub atau GitLab).
Navigasi ke pengaturan SSH pada profil Anda.
Di GitHub: Klik avatar profil Anda > Settings > SSH and GPG keys.
Di GitLab: Klik avatar profil Anda > Preferences > SSH Keys.
Tambahkan kunci baru. Beri judul yang mudah dikenali, lalu tempel kunci publik yang sudah Anda salin ke bidang teks.
Simpan perubahan. 
Tahap 3: Menggunakan SSH dengan Git 
Setelah kunci publik Anda ditambahkan, Anda dapat mulai menggunakan URL SSH untuk mengkloning repositori dan berinteraksi dengannya. 
Kloning repositori
Buka repositori yang ingin Anda kloning di GitHub atau GitLab.
Pilih tab "Code", lalu pastikan Anda memilih opsi "SSH".
Salin URL yang disediakan (contohnya: git@github.com:nama_pengguna/nama_repositori.git).
Di terminal Anda, jalankan perintah git clone, ganti URL dengan URL SSH yang Anda salin:
git clone git@github.com:nama_pengguna/nama_repositori.git 
Mendorong perubahan (push)
Setelah Anda membuat perubahan dan melakukan git commit, Anda dapat mengirimnya ke repositori jarak jauh tanpa perlu otentikasi kata sandi.
git push origin main 
Sumber daya belajar lainnya
Dokumentasi Resmi Git: Buku "Pro Git" menyediakan panduan lengkap tentang Git, termasuk bagian tentang bekerja dengan remote repositories.
Tutorial Online: Situs seperti Atlassian dan GitHub Docs menawarkan panduan langkah demi langkah yang detail.
Video YouTube: Banyak tutorial video tersedia, seperti dari GitKraken, yang menjelaskan cara kerja SSH dan contoh penggunaannya.
* > > 