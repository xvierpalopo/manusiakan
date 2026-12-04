# manusiakan

Skill untuk Claude Code yang menghapus tanda tulisan AI dari teks tanpa mengubah isinya. Ada 26 pola, dengan contoh dalam bahasa Inggris dan Indonesia.

## Isi repo

- `SKILL.md`: alur kerja, aturan suara, dan aturan mode hook.
- `references/humanizer-patterns.md`: daftar 26 pola beserta contoh sebelum dan sesudah.

## Cara pakai

### Mandiri

Minta "manusiakan" atau "humanize", lalu tempel teksnya.

- Teks tempelan: skill mengembalikan rewrite pertama, tanda yang masih lolos, dan rewrite akhir.
- File: skill membaca seluruh file dan hanya mengubah prosa. Kode, perintah, path, YAML, dan URL tidak disentuh. Hasilnya berupa jumlah bagian yang diubah.

Setiap fakta, nama, angka, tanggal, dan kutipan tetap sama. Teks yang sudah terdengar manusiawi dikembalikan apa adanya.

### Hook dari skill lain

Dua skill pendamping memanggil manusiakan otomatis. Keduanya tidak ada di repo ini.

- `akhirdepan` (teks UI): keluarannya hanya teks final. Kutip tipografis, elipsis (…), dan `&nbsp;` yang disengaja tetap utuh. Hasil tidak boleh lebih panjang dari aslinya.
- `tumpukanfull` (README dan docs): hanya prosa yang diubah. Kode, tabel, perintah, path, dan tautan tetap.

## Pemasangan

Salin folder ini ke `~/.claude/skills/manusiakan`, atau buat symlink ke sana.

## Atribusi dan lisensi

Pola di `references/humanizer-patterns.md` disarikan dari [blader/humanizer](https://github.com/blader/humanizer) v4.0.0 (commit `a32f244`), yang berlisensi MIT. Pola dasar proyek itu berasal dari halaman Wikipedia "Signs of AI writing". Padanan bahasa Indonesia adalah adaptasi di repo ini dan tidak ada di repo sumber.

Pemberitahuan lisensi MIT dari repo sumber:

```
MIT License

Copyright (c) 2025 Siqi Chen

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
