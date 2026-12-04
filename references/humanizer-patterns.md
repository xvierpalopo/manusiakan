# 26 Pola Tulisan AI (manusiakan)

Sulingan dari `blader/humanizer` v4.0.0 (MIT, commit a32f244; pola dasar dari Wikipedia "Signs of AI writing"). Padanan **Indonesia (ID) adalah adaptasi**, bukan bagian repo sumber. Urutan = kekuatan: §1-§5 cukup satu temuan; *lemah sendiri* butuh tanda lain di teks yang sama. Perbaikan = nyatakan klaimnya langsung, jangan menambal frasa satu per satu.

## A. Staging: kalimat memberi isyarat penting, bukan fakta
**1. Bukan X melainkan Y.** EN: not X but Y; not just/only/merely X, but Y; "This does not mean X. It means Y."; ekor ", no guessing". ID: "bukan hanya/sekadar/semata-mata X, tetapi juga Y"; "ini bukan soal X, melainkan Y"; "tanpa tebak-tebakan". Perbaiki: tulis klaim Y saja; simpan kontras hanya bila X benar-benar dipercaya pembaca.
EN "It's not just a tool, it's a platform." → "It's a platform for X." ID "Bukan sekadar aplikasi kasir, melainkan solusi bisnis." → "Aplikasi ini mencatat penjualan tiga cabang."

**2. Penutup satu baris & fragmen dramatis.** EN: "That is the real win."; "Read that again."; "Let that sink in."; fragmen berderet "No X. No Y."; "Ultimately,…" yang mengulang vonis. ID: "Itulah kuncinya."; "Dan itu yang terpenting."; "Renungkan sejenak."; "Tanpa X. Tanpa Y."; "Pada akhirnya,…". Perbaiki: potong yang mengulang; gabung fragmen jadi satu klaim spesifik.
ID "Cache memangkas kerja ulang. Itulah keuntungan sebenarnya." → "Cache memangkas kerja ulang."

**3. Ungkapan yang terdengar dalam.** EN: the real question is, at its core, what really matters, the heart of the matter, X is the language/currency of Y. ID: "pada intinya", "sejatinya", "yang sebenarnya penting", "inti persoalannya", "X adalah bahasa universal dari Y". Perbaiki: ganti dengan klaim konkret.
ID "Pada intinya, yang terpenting adalah kesiapan organisasi." → "Hasilnya bergantung pada kesiapan organisasi mengubah kebiasaan."

**4. Pengantar yang memanggungkan titik.** EN: Let's dive in, here's what you need to know, Honestly?, Here's the thing, "the hard part is" (tanpa menyebut bagiannya). ID: "Mari kita selami", "Mari kita bahas", "Berikut yang perlu Anda ketahui", "Jujur saja,", "Begini,", "Bagian tersulitnya adalah". Perbaiki: hapus pengantar; sebut hal yang dimaksud. "Jujur" di dalam kalimat santai itu normal.
ID "Mari kita selami cara kerja cache di Next.js." → "Next.js menyimpan cache di beberapa lapis: memoization request, data cache, router cache."

**5. Berdebat dengan siapa-siapa.** EN: I'm not saying, To be clear, Don't get me wrong, A tempting approach would be, You might think… but. ID: "Bukan berarti…", "Jangan salah paham,", "Perlu dicatat bahwa", "Mungkin Anda berpikir… namun". Perbaiki: hapus pembelaan atas keberatan yang tak ada; bila memuat klaim nyata, tulis klaimnya.
ID "Bukan berarti dokumentasi tidak penting, namun masalahnya adalah agen bisa memakai instruksinya atau tidak." → "Masalahnya: bisakah agen memakai instruksi itu saat bertindak."

## B. Ritme berdasarkan aturan
**6. Triad paksa.** "innovation, inspiration, and insights"; tiga contoh paralel; tiga fakta pendek lalu pelajaran. ID: "cepat, aman, dan andal"; "efisien, efektif, dan terukur". Perbaiki: periksa tiap butir menambah ide berbeda; gabung atau kembangkan satu. Tiga butir yang nyata boleh.
ID "Platform ini cepat, aman, dan andal." → "Platform ini memproses pesanan dalam 2 detik dan mengenkripsi data di perangkat."

**7. Awal kalimat berulang.** Beberapa kalimat berturut-turut dimulai subjek sama (She… She…; ID: "Kami… Kami… Kami…"; "Dengan… Dengan…"). Perbaiki: gabung, ganti subjek, atau mulai dari aksi. Pengulangan sengaja untuk ritme boleh.

**8. Tanda pisah di mana-mana.** Hasil akhir **tanpa** em dash (—), en dash (–), atau ` -- ` sebagai tanda pisah, kecuali contoh tulisan user memakainya (tiru lajunya). Ganti dengan titik, koma, titik dua, atau kurung. Tanda hubung di kode, perintah, path, URL tetap. ID sama. *Lemah sendiri.*

**9. Kualifikasi bertumpuk.** EN: to be fair, could potentially, might arguably, it's also possible. ID: "mungkin saja dapat berpotensi", "bisa jadi dalam beberapa kasus", "sepertinya cenderung". Perbaiki: simpan hanya yang didukung sumber dan dibutuhkan makna; catatan cakupan, legal, keselamatan tetap. *Lemah sendiri.*
ID "Kebijakan ini mungkin saja dapat berpotensi memengaruhi hasil." → "Kebijakan ini dapat memengaruhi hasil."

**10. Kata majemuk ber-hubung di mana-mana.** EN: "the report is high-quality" → "high quality" (hubung hanya sebelum kata benda: a high-quality report). ID: tidak berlaku, lewati. *Lemah sendiri.*

**11. Pasif & subjek hilang.** EN: "Results are preserved automatically." ID: "telah dilakukan", "akan diproses", "dapat diakses" tanpa pelaku. Perbaiki: sebut pelakunya bila itu memperjelas ("Sistem menyimpan hasilnya otomatis."). *Lemah sendiri.*

## C. Inflasi & otoritas pinjaman
**12. Kata AI yang kebanyakan.** EN: additionally, align with, crucial, delve, enhance, garner, highlight (kata kerja), intricate, key (adj), landscape, meticulous, pivotal, robust (kiasan), showcase, tapestry, testament, underscore, vibrant. ID: "krusial", "esensial", "holistik", "komprehensif", "optimal", "memanfaatkan", "menyelami", "mengeksplorasi", "lanskap", "ekosistem", "sinergi", "terobosan", "revolusioner", "seamless", "cutting-edge", "game-changer", "end-to-end". Kata-kata ini tanda di mana pun muncul (terutama bergerombol); pemakaian teknis literal tetap boleh. Perbaiki: kata biasa, atau fakta spesifik.
ID "Solusi revolusioner dengan pengalaman seamless." → "Aplikasi yang membuka laporan dalam satu ketukan."

**13. Signifikansi digelembungkan.** EN: stands as a testament, pivotal moment, plays a key role, underscores its importance, evolving landscape, the future looks bright; bagian "Challenges and Outlook". ID: "di era digital saat ini", "di tengah pesatnya perkembangan teknologi", "menjadi bukti nyata", "momen penting", "memainkan peran kunci", "masa depan yang cerah", "perjalanan menuju keunggulan". Perbaiki: simpan faktanya, buang bobotnya; akhiri di fakta konkret terakhir, potong paragraf penutup bernada janji.
ID "Di era digital saat ini, UMKM memegang peran kunci." → "UMKM menyumbang [angka] PDB menurut [sumber]." (isi hanya dengan angka yang benar dan bersumber; bila tak ada, potong kalimatnya.)

**14. Hubungan kabur.** EN: associated with, in connection with, linked to, tied to. ID: "berkaitan dengan", "terkait dengan", "berhubungan dengan", "dikaitkan dengan". Perbaiki: sebut hubungannya (pendiri, pemasok, penyebab). Bila tak tahu, biarkan.

**15. Frasa -ing/pendamping dangkal.** EN: highlighting, underscoring, ensuring, reflecting, fostering, showcasing. ID: ", yang menegaskan…", ", sehingga memastikan…", ", mencerminkan komitmen…", ", mendorong…", ", menyoroti…". Perbaiki: simpan faktanya; simpan frasa pendamping hanya bila sumber mendukung klaimnya.

**16. Bahasa iklan.** EN: nestled, in the heart of, breathtaking, stunning, renowned, rich (kiasan), must-visit. ID: "terletak di jantung", "memukau", "menawan", "kaya akan budaya", "wajib dikunjungi", "terkemuka", "beragam" berlebihan. Perbaiki: sebut apa benda itu.
ID "Terletak di jantung kota yang memukau, kafe ini menawarkan pengalaman tak terlupakan." → "Kafe ini buka di Jalan Braga, Bandung."

**17. Otoritas pinjaman.** EN: experts argue, observers have cited, industry reports, featured in [daftar media]. ID: "para ahli berpendapat", "menurut berbagai sumber", "banyak pengamat menilai", "dimuat di berbagai media ternama", "dipercaya ribuan pengguna". Perbaiki: sebut sumber dan isinya, atau potong klaim tak bersumber. Ketiadaan sitasi saja bukan tanda.

**18. Menghindari "adalah/ada/punya".** EN: serves as, stands as, functions as, boasts, features, offers. ID: "berfungsi sebagai", "hadir sebagai", "menghadirkan", "menawarkan" berlebihan. Perbaiki: pakai kata kerja sederhana. "Merupakan" yang wajar tidak ditandai.
ID "Galeri ini menghadirkan empat ruang." → "Galeri ini punya empat ruang."

## D. Format berdasarkan aturan
**19. Tebal sebagai hiasan.** Kata ditebalkan tanpa alasan; daftar vertikal dengan label tebal + titik dua di setiap butir. Perbaiki: hapus tebal; ubah daftar berlabel jadi prosa bila label tak membawa informasi. ID sama.

**20. Heading dekoratif.** Title Case di setiap kata, emoji atau panah (→) sebagai hiasan, garis pemisah antar-section, judul level-1 yang mengulang judul. Perbaiki: sentence case, tanpa dekorasi, judul sekali. ID: judul "Strategi Pemasaran Digital Yang Efektif" → "Strategi pemasaran digital".

**21. Kutip melengkung.** “…” muncul di tempat yang memakai kutip lurus "…". Biasanya hasil auto-curl editor, jadi *lemah sendiri*. Luruskan hanya di teks polos/markdown/dokumen kode. **Teks UI dari `akhirdepan`: jangan, kutip tipografis dan elipsis (…) disengaja.**

## E. Sisa chat & draf: hapus langsung
**22. Residu chatbot.** EN: I hope this helps, Certainly!, Great question!, You're absolutely right, Want me to…?, let me know. ID: "Semoga membantu!", "Tentu!", "Pertanyaan bagus!", "Anda benar sekali", "Apakah Anda ingin saya…?", "Berikut adalah…". Perbaiki: buang pembungkus, simpan isinya. Tanda paling jelas dan paling mudah terlewat bila membungkus isi nyata.

**23. Batas pengetahuan & tebakan.** EN: as of [date], up to my last training update, not publicly available, likely [grew up], it is believed that. ID: "per tanggal…", "hingga pembaruan terakhir saya", "informasi terbatas", "tidak tersedia untuk publik", "kemungkinan besar", "diyakini bahwa". Perbaiki: tulis apa yang sumber tidak tunjukkan, atau potong kalimatnya.

**24. Heading diulang di kalimat pertama.** Heading "Performa" lalu "Kecepatan itu penting." Perbaiki: hapus kalimat pengulang.

**25. Menulis tentang dokumen, bukan topiknya.** EN: "was added to replace", "generated from", "anything unconfirmed is flagged rather than guessed", "the table below compares". ID: "dibuat untuk menggantikan", "disusun dari berbagai sumber", "tabel di bawah ini membandingkan", "bagian ini diorganisasi berdasarkan". Perbaiki: sebut versi lama hanya di changelog; simpan kredit sumber dan catatan yang mengubah tindakan pembaca; nyatakan konvensi sekali, hanya bila tak bisa disimpulkan. *Satu deskripsi halaman = lemah sendiri.*

## F. Salah pembaca
**26. Menjelaskan ulang yang pembaca tahu.** Balasan pendek yang mengulang masalah, diagnosis, dan bukti sebelum sampai ke keputusan; jawabannya di baris terakhir. Hanya bertindak bila konteks percakapan terlihat atau jelas sebuah balasan. Perbaiki: mulai dari keputusan, simpan satu fakta yang belum dimiliki pembaca dan tautan yang perlu; diagnosis dan bukti ke tiket/dokumen terpisah.

## Jangan bertindak
Pola adalah pilihan default; manusia boleh memakainya sengaja. Biarkan di dalam kutipan, judul, nama diri, atau bagian yang membahas frasanya. Jaga detail berciri penulis: detail ganjil yang spesifik, perasaan campur aduk, rujukan berbatas era, pilihan orang pertama, sisipan atau koreksi diri yang tulus. Teks sebelum 30 Nov 2022 bukan tulisan AI.
