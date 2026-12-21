# Panduan update Delta Billing HuB

Panduan memperbarui aplikasi yang **sudah terpasang**. Data transaksi, member, stok, pengaturan & login **tetap**.
Belum pernah memasang? Lihat halaman utama: <https://github.com/deindr4/billing-rental-ps>

| Yang diperbarui | File di [halaman rilis](https://github.com/deindr4/billing-rental-ps/releases/latest) | Lama |
|---|---|---|
| [1. PC rental (Windows)](#1-pc-rental-windows) | `BillingPS-Setup-<versi>.exe` | aplikasi mati ± 2–5 menit |
| [2. Server cloud](#2-server-cloud-hanya-bila-punya) (hanya bila punya) | `BillingPS-cloud-<versi>.tar.gz` | beberapa menit |
| [3. TV](#3-tv) (hanya bila APK-nya baru) | ikut otomatis dari installer Windows | bertahap |

**Punya PC rental dan server cloud?** Perbarui keduanya di hari yang sama, **cloud dulu**, lalu PC rental. Selama
versinya berbeda, sinkron tetap jalan, tetapi data dari fitur baru bisa belum ikut tersalin.

---

## Sebelum update

1. Pilih waktu **sepi**, sebaiknya sebelum buka atau sesudah tutup. Kasir tidak bisa dipakai beberapa menit.
2. Selesaikan pembayaran yang sedang diproses. Tutup kas dulu bila sudah di akhir shift.
3. Buat cadangan: **Admin → Sistem → Backup & Restore** → buat backup → **unduh** dan simpan di flashdisk / HP.
   Installer juga membuat backup sendiri, ini untuk jaga-jaga.
4. Catat versi sekarang: **Admin → Sistem → Pemeliharaan sistem → Update aplikasi**, baris *Versi terpasang*.

---

## 1. PC rental (Windows)

Dikerjakan **di PC rental itu sendiri** (bukan dari tablet kasir), dengan akun administrator Windows.

1. Buka **Admin → Sistem → Pemeliharaan sistem**, cari bagian **Update aplikasi**.
2. Klik **Cek sekarang**. Bila ada versi baru, tertulis *tersedia* beserta catatan fiturnya.
3. Klik **Unduh BillingPS-Setup-….exe** dan tunggu sampai selesai (± 150 MB).
   Tombolnya tidak ada? Unduh langsung dari
   [halaman rilis](https://github.com/deindr4/billing-rental-ps/releases/latest) → bagian **Assets**.
4. Klik dua kali file itu.
   - Muncul *Windows protected your PC* → pastikan file berasal dari halaman rilis di atas → **More info** →
     **Run anyway**.
   - Muncul pertanyaan izin administrator → **Yes**.
5. Ikuti sampai selesai. Installer tahu aplikasi sudah terpasang, jadi **tidak menanyakan nama rental atau akun lagi**.
   Otomatis: backup database → hentikan layanan → ganti program → perbarui database → nyalakan layanan.
   **Jangan mematikan PC** selama proses ini.
6. Di tablet / PC kasir, muat ulang halaman dengan **Ctrl + F5** (di tablet: tutup tab lalu buka lagi).

**PC RAM 4 GB** yang dipasang dengan EXE **LowRam**: boleh update dengan EXE biasa. Mode hemat RAM tetap dipakai.

### Cek berhasil

- [ ] **Pemeliharaan sistem → Update aplikasi**: *Versi terpasang* = versi baru, tertulis *sudah terbaru*.
- [ ] Halaman kasir terbuka dan unit tampil seperti biasa.
- [ ] TV tersambung (status online).
- [ ] Coba mulai lalu batalkan satu sesi.

---

## 2. Server cloud (hanya bila punya)

Lewati bagian ini bila hanya memakai PC rental. Perlu akses **root (SSH)** ke server. Pilih sesuai cara
memasangnya dulu. Ganti `1.4.24` dengan versi terbaru.

### A. Dipasang dengan `pasang-debian.sh` (Cloudflare Tunnel)

```bash
cd /root
V=1.4.24
wget https://github.com/deindr4/billing-rental-ps/releases/download/v$V/BillingPS-cloud-$V.tar.gz
wget https://github.com/deindr4/billing-rental-ps/releases/download/v$V/BillingPS-cloud-$V.tar.gz.sha256
sha256sum -c BillingPS-cloud-$V.tar.gz.sha256
tar -xzf BillingPS-cloud-$V.tar.gz -C /root ./pasang-debian.sh
bash /root/pasang-debian.sh /root/BillingPS-cloud-$V.tar.gz
```

`sha256sum` harus menjawab **OK**. Bila tidak, unduhan rusak: hapus filenya lalu unduh ulang.

### B. Dipasang dengan `pasang-vps.sh` (IP publik)

```bash
wget -O pasang-vps.sh https://github.com/deindr4/billing-rental-ps/releases/latest/download/pasang-vps.sh
sudo bash pasang-vps.sh
```

Skrip mengunduh versi terbaru sendiri.

### C. CloudPanel

Ganti `billing.contoh.com` dengan domain Anda, lalu jalankan sebagai root:

```bash
V=1.4.24; DOMAIN=billing.contoh.com
SITE=$(ls -d /home/*/htdocs/$DOMAIN); U=$(stat -c %U "$SITE"); RUMAH=$(dirname "$(dirname "$SITE")")
P="$RUMAH/BillingPS-cloud-$V.tar.gz"
wget -O "$P" https://github.com/deindr4/billing-rental-ps/releases/download/v$V/BillingPS-cloud-$V.tar.gz
chown "$U" "$P"
D=/tmp/billingps-update; rm -rf "$D"; install -d -o "$U" "$D"
tar -xzf "$P" -C "$D" ./pasang-site.sh; chown "$U" "$D"/*
su -s /bin/bash "$U" -c "SITE=$SITE bash $D/pasang-site.sh $P"
supervisorctl restart billingps-antrean billingps-realtime billingps-jadwal
rm -rf "$D"
```

### Cek berhasil

Ketiga cara melakukan backup, memperbarui database, lalu menyalakan situs lagi. Setelah selesai:

```bash
supervisorctl status | grep billingps
```

- [ ] `billingps-antrean`, `billingps-realtime` & `billingps-jadwal` semuanya **RUNNING**.
- [ ] **Admin → Sistem → Pemeliharaan sistem** di cloud menampilkan versi baru.

---

## 3. TV

APK TV tidak selalu berubah. Versinya tertulis di catatan setiap rilis.

- APK baru **ikut di installer Windows** dan dikirim bertahap ke TV yang sedang tidak dipakai main.
- Di TV muncul layar pemasang Android → tekan **Instal** dengan remote.
- Ingin sekaligus: **Admin → Rental → Perangkat TV → Push update ke semua TV**.

---

## Bila bermasalah

| Gejala | Yang dilakukan |
|---|---|
| Kasir belum menampilkan fitur baru | Ctrl + F5, lalu cek *Versi terpasang*. Pastikan alamat yang dibuka memang server yang sudah diperbarui (lokal atau cloud) |
| *Cek sekarang* gagal | PC tidak tersambung internet. Unduh EXE dari perangkat lain, pindahkan lewat flashdisk |
| Halaman tidak terbuka setelah update | Tunggu 2 menit. Buka **Delta Billing HuB Monitor** di Desktop → restart layanan yang mati. Masih gagal: restart PC |
| Installer berhenti dengan pesan gagal | Restart PC, jalankan installer yang sama sekali lagi. Log: `C:\BillingPS\logs\perbarui-*.log` |
| Error soal tabel / kolom database | **Pemeliharaan sistem → Tindakan**: Backup → Update database → Pasang ulang trigger sinkron → Optimalkan → Restart antrean & realtime |
| TV tidak tersambung | Pastikan IP PC rental tidak berubah, lalu matikan & nyalakan TV |

**Jangan** uninstall lalu pasang ulang untuk memperbaiki update: cukup jalankan installer lagi.

Masih buntu? Kirim foto pesan errornya dan file log di atas ke Telegram [t.me/deindr4](https://t.me/deindr4).
Jangan mengirim isi file `.env`, password, atau file backup ke grup.
