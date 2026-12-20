# Gaple Underground

Game gaple (domino) di browser dengan gaya balap jalanan neon. Bisa dimainkan di HP maupun laptop, tanpa instal apa pun.

**Main sekarang:** buka link GitHub Pages repo ini (Settings → Pages).
Di HP, pilih **Tambahkan ke Layar Utama** supaya terbuka seperti aplikasi.

## Mode
- **Lawan Bot**: tiga bot dengan level Santai, Jago, atau Dewa. Tombol **Dewa** (Bisikan Dewa) menandai kartu terbaik dengan peluang menang, risiko kalah, dan alasannya. Bisikan menebak kartu lawan hanya dari meja dan langkah yang sudah mereka mainkan, lalu mensimulasikan sisa permainan ratusan kali.
- **Satu HP**: 2–4 orang gantian pegang HP; kartu ditutup setiap ganti giliran.

## Aturan meja
- 4 pemain, 28 kartu, masing-masing 7. Giliran berlawanan arah jarum jam.
- Game pertama: pemegang 0-0 wajib membuka dengan 0-0. Pemenang bebas membuka game berikutnya.
- Habis kartu duluan menang. Yang kalah adalah pemain dengan skor (jumlah titik di tangan) terbanyak, dan dia yang mengocok game berikutnya.
- Skor kalah sama: kartu lebih banyak yang kalah, lalu yang memegang balak (balak lebih besar). Kalau masih sama dan tidak ada yang memegang balak, diundi: 3 kartu tertutup, masing-masing memilih satu, kartu terbesar kalah.
- Siang: kedua ujung sama. Begitu angkanya habis, game langsung dinilai. Pembuat siang menang kalau skornya paling kecil sendirian; kalau seri atau lebih besar, dia kalah, skor terkecil yang menang (seri: kartu lebih sedikit, lalu yang tidak memegang balak, masih sama dua-duanya menang), dan game berikutnya dibuka dengan balak angka siang. Kalau kartu angka siang tinggal balaknya, pemegang balak itulah yang siang.
- 5 balak atau lebih di tangan: langsung menang dan membuka game berikutnya; skor terbanyak kalah dan mengocok.
- Balak kosong mati (0-0 belum turun, 0-1 sampai 0-6 sudah turun, dan tidak ada ujung 0) dihitung skor 25. Kalau kartu terakhir yang dibuang menutup 0 terakhir, 0-0 juga mati (25) walaupun ujungnya masih 0, karena game sudah selesai. Saat siang 0, pemegang 0-0 yang menyatakan siang, jadi 0-0 tidak mati.
- Papan skor: kalah menyalakan garis (merah). Selama belum juara 1, garis bertambah setiap game (hitam). Juara 1 menghentikannya. Tidak ada batas sesi; papan skor menampung garis sebanyak apa pun.

## Teknis
Satu file `index.html` tanpa server dan tanpa build. Kocokan memakai angka acak kriptografis dari browser, ditambah waktu dan posisi setiap ketukanmu di layar, dan setiap game baru dimulai dengan animasi kocok dan bagi kartu. Bot hanya melihat kartunya sendiri, kartu di meja, dan jumlah kartu lawan. Bot Jago dan Dewa berusaha menutup balak lawan (mulai dari yang terbesar) tanpa menutup balaknya sendiri.
