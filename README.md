# Notifikasi kuota Bromo, Semeru, dan Ranu Regulo

Bot Python ini memeriksa kuota di [situs TNBTS](https://bromotenggersemeru.id/) dan mengirim kabar lewat Telegram saat kuota memenuhi batas yang kamu pilih. Pemesanan tetap dilakukan di situs TNBTS.

[Cek kuota sekali](#cek-kuota-sekali) · [Hubungkan Telegram](#hubungkan-telegram) · [Pantau otomatis](#pantau-otomatis) · [Menu Telegram](#menu-telegram)

## Cek kuota sekali

Buka terminal di folder proyek. Gunakan Python 3.10 atau lebih baru dengan koneksi internet. Perintah pertama ini memeriksa Bromo untuk bulan berjalan tanpa mengirim pesan atau menyimpan hasil ke disk.

```sh
python3 tnbts_restock_bot.py --site bromo --dry-run
```

Di Windows, ganti `python3` dengan `py -3`. Lihat `rows_checked` untuk jumlah baris yang terbaca dan `available` untuk tanggal yang memenuhi batas. Jika `rows_checked` bernilai nol, periksa juga kalender di situs TNBTS.

| Tujuan | Pilihan lokasi |
| --- | --- |
| Bromo | `--site bromo` |
| Semeru | `--site semeru` |
| Ranu Regulo | `--site ranu-regulo` |

## Hubungkan Telegram

Buat bot melalui [BotFather](https://t.me/BotFather), lalu kirim pesan ke bot agar ID chat bisa ditemukan. Contoh berikut memakai terminal macOS atau Linux. Isi nilai pribadi hanya di perangkatmu.

```sh
export TELEGRAM_BOT_TOKEN="ganti-dengan-token-bot"
python3 tnbts_restock_bot.py --get-chat-ids
```

Pilih ID chat tujuan dari hasil perintah tadi, lalu tetapkan di terminal yang sama.

```sh
export TELEGRAM_CHAT_ID="ganti-dengan-id-chat"
```

## Pantau otomatis

Contoh ini memantau Semeru dan Ranu Regulo setiap lima menit. Bot mengirim notifikasi jika tersedia sedikitnya dua tempat untuk satu tanggal.

```sh
python3 tnbts_restock_bot.py --site semeru --site ranu-regulo --threshold 2 --loop --interval 300 --state-file ./state.json
```

**Kapan pesan dikirim?** Pada pemeriksaan pertama, bot memberi tahu semua tanggal yang memenuhi batas. Sesudahnya, notifikasi muncul untuk tanggal baru atau tanggal yang kembali memenuhi batas. Jika kuota berubah dari 1 → 3 → 4 dengan batas 2, pesan muncul saat kuota mencapai 3. Biarkan `state.json` tersimpan agar bot bisa membandingkan hasil antarpengecekan.

Tekan **Ctrl+C** untuk berhenti.

| Opsi | Fungsi |
| --- | --- |
| `--month YYYY-MM` | Tentukan bulan. Ulangi opsi ini untuk beberapa bulan. Jika kosong, bot memakai bulan berjalan saat dimulai. |
| `--date-contains "10 Mei 2027"` | Saring tanggal sesuai tulisan di kalender. Sesuaikan juga `--month 2027-05`. |
| `--threshold 2` | Beri tahu saat ada minimal dua tempat. Nilai bawaan 1. |
| `--loop --interval 300` | Periksa berkala setiap 300 detik. Jeda minimum 60 detik. |
| `--state-file ./state.json` | Simpan hasil terakhir di folder kerja. |
| `--quiet` | Sembunyikan keluaran rutin di terminal. |

## Menu Telegram

Mode ini melayani permintaan lewat chat. Setelah mengatur token dan ID chat, jalankan perintah berikut.

```sh
python3 tnbts_restock_bot.py --telegram-menu
```

Kirim `/start` lalu pilih **Bromo**, **Semeru**, atau **Ranu Regulo**. Tambahkan `--menu-month 2027-05` untuk memilih bulan tertentu. Ganti nilainya dengan periode yang ingin kamu cek.

Untuk membatasi menu ke satu chat, pastikan `TELEGRAM_CHAT_ID` terisi dan hilangkan opsi `--public-menu`. Jika ID chat kosong atau `--public-menu` dipakai, menu dapat merespons chat lain.

<details>
<summary>Contoh pemantauan beberapa bulan dan penjadwalan di server</summary>

Periksa Bromo pada dua bulan sekaligus tanpa mengirim pesan.

```sh
python3 tnbts_restock_bot.py --site bromo --month 2027-05 --month 2027-06 --dry-run
```

Untuk menjalankan satu pemeriksaan setiap lima menit melalui cron, sesuaikan jalur direktori di bawah. Simpan kedua baris `export` di berkas privat `telegram.env` di luar repositori. Pilih cron atau `--loop` agar jadwal tidak berjalan ganda.

```cron
*/5 * * * * cd /path/ke/repositori && . /path/ke/telegram.env && python3 ./tnbts_restock_bot.py --site bromo --state-file ./state.json --quiet >> ./bot.log 2>&1
```

Alternatif lain untuk menjalankan `--loop` di server adalah systemd, screen, atau tmux.

</details>

<details>
<summary>Referensi teknis pengambilan data</summary>

[Program utama](tnbts_restock_bot.py) membaca tabel dari `POST https://bromotenggersemeru.id/website/home/get_view` dengan parameter `action=kapasitas`, `year_month`, dan `id_site`. ID lokasi untuk Bromo, Semeru, dan Ranu Regulo masing-masing adalah `4`, `8`, dan `7`. Ranu Regulo juga menggunakan `jenis_kegiatan=Berkunjung`.

</details>
