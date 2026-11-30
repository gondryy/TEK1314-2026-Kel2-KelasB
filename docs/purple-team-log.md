# Purple Team Log — Siklus Pengujian, Deteksi, dan Mitigasi

**Mata Kuliah:** TEK1314 - Keamanan Siber (D4 Teknologi Rekayasa Komputer SV IPB)  
**Kelompok:** 2 — Kelas B  
**Lead Analyst:** Dini Eka Rahmawati  
**Anggota Tim:**
* **Red Team:** Juan Benedict Tanoto
* **Blue Team:** Phiello Abraham & Muhamad Raditya

**Skenario:** Sistem Automatic Chicken Feeder Berbasis IoT (Replika Server & Web/API Feeder)  
**Fokus:** Siklus Kolaborasi Red Team vs Blue Team (Purple Team Loop)  
**Status:** Selesai & Terverifikasi

---

## 1. Ringkasan Topologi & Lingkungan Pengujian

| Node | Hostname | IP Address | Segmen VirtualBox (Adapter 1) | Peran | Komponen Utama |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Attacker Node** | `kali` | `10.10.2.2/24` | `Router-Attacker` (`10.10.2.0/24`) | Red Team (Penyerang) | Kali Linux (CLI), Nmap, `mitmproxy`, Python3 (`slowloris.py`) |
| **Target Node** | `server` | `10.20.2.2/24` | `Router-Target` (`10.20.2.0/24`) | Korban (Replika IoT) | Ubuntu Server 22.04.5 LTS, Apache2 :80, Node.js (Express + Prisma ORM), PostgreSQL, OpenSSH :22 |
| **Monitoring Node** | `securityonion` | `10.30.2.2/24` (NIC 1)<br>*No IP / SPAN* (NIC 3) | `Router-Management` (`10.30.2.0/24`)<br>& Mirror Port (`G0/3`) | Blue Team (Pemantau) | Security Onion Lab (Wireshark Deep Packet Inspection via Port Mirroring) |

Arsitektur jaringan dibangun menggunakan VirtualBox Internal Network terfragmentasi yang dihubungkan oleh Router dengan port mirroring (`G0/3` → `NIC 3` Security Onion pada mode *Promiscuous*) untuk menyadap lalu lintas antara `Router-Attacker` dan `Router-Target`.

---

## 2. Metodologi Purple Team Loop

Purple Team Loop menerapkan siklus iteratif lima tahap untuk memvalidasi efektivitas pertahanan dan visibilitas deteksi:
```text
[Tahap 1: Attack Execution] ──► [Tahap 2: Detection Analysis] ──► [Tahap 3: Defense Gap Analysis]
             ▲                                                                   │
             │                                                                   ▼
[Tahap 5: Retest & Verification] ◄─────────────────────────────── [Tahap 4: Mitigation & Hardening]
```
1. **Tahap 1 — Attack Execution:** Red Team mengeksekusi skenario serangan terukur sesuai `docs/redteam/attack_plan.md` dari node Attacker (`10.10.2.2`).
2. **Tahap 2 — Detection Analysis:** Blue Team menganalisis visibilitas serangan melalui pemantauan lalu lintas paket (*packet capture*) pada Wireshark di Security Onion (`NIC 3`) serta log lokal Target Node.
3. **Tahap 3 — Defense Gap Analysis:** Evaluasi bersama untuk mengidentifikasi celah konfigurasi sistem atau mekanisme pertahanan yang sudah ada.
4. **Tahap 4 — Mitigation & Hardening:** Blue Team menerapkan kontrol keamanan dan *hardening* pada Target Node (`docs/blueteam/Hardening Checklist.md`).
5. **Tahap 5 — Retest & Verification:** Red Team mengulang serangan yang sama untuk memverifikasi bahwa kontrol keamanan berhasil menggagalkan atau memitigasi serangan.

---

## 3. Matriks Skenario Purple Team Loop

| ID | Nama Skenario | Target Layanan | Hasil Sebelum Mitigasi | Hasil Setelah Mitigasi | Status Akhir |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SCN-01** | Network Reconnaissance & Service Enumeration | Host Network Target (`10.20.2.2`) | Port 22 & 80 terbuka, versi exact `Apache/2.4.52 (Ubuntu)` & `OpenSSH 8.9p1` terekspos | Port 22 `filtered` (diblokir UFW), hanya port 80 terbuka dengan banner generik `Apache httpd` | **Pass** |
| **SCN-02** | Eksploitasi Kerentanan Web/API (SQL Injection) | Web/API Feeder (`http://10.20.2.2:80`) | Diuji injeksi `' OR 1=1 --` via `mitmproxy`; aplikasi terlindungi ORM Prisma | Permintaan injeksi ditolak (`{"success": false}`), tidak ada *authentication bypass* | **Pass (Secure by Design)** |
| **SCN-03** | Application Layer Denial of Service (Slowloris) | Web Server Apache (`http://10.20.2.2:80`) | Worker Apache penuh, permintaan ke server melambat; modul anti-DoS (`mod_evasive`) belum terpasang | IP penyerang terblokir oleh rate-limiting/anti-DoS; akses via proxy attacker mengembalikan `502 Bad Gateway` sementara layanan utama tetap aman | **Pass** |

---

## 4. Rincian Pelaksanaan Siklus per Skenario

### SCN-01: Network Reconnaissance & Service Enumeration

* **Tahap 1 — Attack Execution:**
  Red Team menjalankan pemindaian penuh seluruh port dan deteksi versi layanan terhadap Target Node dari Kali Linux (`10.10.2.2`):
  ```bash
  nmap -sV -p- 10.20.2.2
  ```
  *Hasil Sebelum*: Port `22/tcp` (`OpenSSH 8.9p1 Ubuntu`) dan port `80/tcp` (`Apache httpd 2.4.52 ((Ubuntu))`) terdeteksi `open` beserta informasi detail versi sistem operasi. Bukti: [nmap-before.txt](blueteam/Evidence-Logs/Phase1-Baseline/nmap-before.txt), [apache-before.txt](blueteam/Evidence-Logs/Phase1-Baseline/apache-before.txt).

* **Tahap 2 — Detection Analysis:**
  Blue Team memantau trafik jaringan pada interface sensor (`NIC 3`) menggunakan Wireshark (filter: `ip.src == 10.10.2.2 && tcp.flags.syn == 1 && tcp.flags.ack == 0`). Terdeteksi lonjakan pengiriman paket TCP `SYN` ke ribuan port tujuan pada `10.20.2.2` dalam waktu singkat yang mengindikasikan aktivitas port scanning. Bukti: [Blue Team SCN 01](<blueteam/Evidence-Logs/Phase2-AfterAttack/SCN 01.jpeg>).

* **Tahap 3 — Defense Gap Analysis:**
  Pada kondisi awal, firewall host UFW belum aktif (`Status: inactive`) sehingga seluruh layanan dapat dijangkau langsung dari subnet attacker. Selain itu, header HTTP Apache secara default membocorkan versi spesifik web server dan distro OS. Bukti: [ufw-before.txt](blueteam/Evidence-Logs/Phase1-Baseline/ufw-before.txt), [baseline-before.txt](blueteam/Evidence-Logs/Phase1-Baseline/baseline-before.txt).

* **Tahap 4 — Mitigation & Hardening:**
  1. Mengaktifkan UFW dengan kebijakan *default deny incoming*, mengaktifkan logging, dan membatasi akses port dari jaringan luar (`Hardening Checklist B1`):
  ```bash
  sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw logging on
  ```
  2. Menyembunyikan informasi versi server pada `/etc/apache2/conf-available/zz-hardening.conf` (`Hardening Checklist B2`):
  ```apache
  ServerTokens Prod
ServerSignature Off
  ```
  Bukti: [ufw-after.txt](blueteam/Evidence-Logs/Phase1-Baseline/ufw-after.txt), [apache-after.txt](blueteam/Evidence-Logs/Phase1-Baseline/apache-after.txt).

* **Tahap 5 — Retest & Verification:**
  Red Team mengulang pemindaian Nmap pada Target Node:
  ```bash
  nmap -sV -p- 10.20.2.2
  ```
  *Hasil Verifikasi*: Pemindaian mengonfirmasi 65.534 port berstatus *filtered* (termasuk port *22/tcp* SSH yang tidak lagi dapat diakses dari Attacker Zone). Hanya port *80/tcp* yang berstatus *open* dengan banner generik *Apache httpd* tanpa versi spesifik maupun informasi OS. Bukti: [nmap-after.txt](blueteam/Evidence-Logs/Phase1-Baseline/nmap-after.txt).

### SCN-02: Eksploitasi Kerentanan Aplikasi Web / API Feeder (SQL Injection)

* **Tahap 1 — Attack Execution:**
  Karena environment Kali Linux berjalan pada mode antarmuka baris perintah (CLI) tanpa GUI, Red Team menggunakan **`mitmproxy`** (sebagai pengganti Burp Suite / OWASP ZAP) untuk mencegat (*intercept*) dan memodifikasi permintaan HTTP menuju `http://10.20.2.2:80`. Red Team menyuntikkan *payload* SQL Injection pada parameter input autentikasi:
  ```text
  ' OR 1=1 --
  ```
  Bukti: [Red Team SCN 02](<redteam/Evidence-Logs/SCN 02.jpeg>).

* **Tahap 2 — Detection Analysis:**
  Blue Team melakukan inspeksi paket HTTP pada Wireshark (filter: `ip.addr == 10.20.2.2 && http`) melalui port mirror `NIC 3`. Menggunakan fitur *Follow → HTTP Stream*, muatan teks `' OR 1=1 --` pada permintaan HTTP dari `10.10.2.2` terlihat jelas di jaringan karena komunikasi berjalan di atas HTTP tanpa enkripsi TLS, diikuti paket balasan server yang menolak permintaan tersebut. Bukti: [Blue Team SCN 02](<blueteam/Evidence-Logs/SCN 02.jpeg>).

* **Tahap 3 — Defense Gap Analysis:**
  Audit Lynis menunjukkan modul Web Application Firewall (`ModSecurity`, kontrol `HTTP-6643`) tidak terpasang pada lapisan reverse proxy Apache. Namun, hasil pengujian menunjukkan backend aplikasi berbasis Node.js/Express telah menggunakan **Prisma ORM** yang secara bawaan menerapkan *parameterized queries* (*prepared statements*). Bukti: [`baseline-after.txt`](blueteam/Evidence-Logs/Phase1-Baseline/baseline-after.txt).

* **Tahap 4 — Mitigation & Hardening:**
  Tidak diperlukan modifikasi kode atau konfigurasi tambahan (*No Change Required*), karena arsitektur *parameterized query* pada Prisma ORM terbukti sudah mengamankan lapisan akses database PostgreSQL dari injeksi SQL mentah.

* **Tahap 5 — Retest & Verification:**
  *Hasil Verifikasi:* Server Target menolak muatan `' OR 1=1 --` dan secara konsisten mengembalikan respons JSON:
  ```json
  {"success": false}
  ```
  Penyerang gagal menembus mekanisme autentikasi maupun memanipulasi jadwal pemberian pakan ayam otomatis.

---

### SCN-03: Application Layer Denial of Service (Slowloris)

* **Tahap 1 — Attack Execution:**
  Red Team mengeksekusi serangan *Layer 7 Denial of Service* dengan membuka 500 koneksi HTTP parsial secara bersamaan untuk menghabiskan *worker thread* peladen Apache:
  ```bash
  python3 slowloris.py 10.20.2.2 -s 500
  ```
  *Hasil Sebelum:* Apache menerima seluruh koneksi lambat hingga kapasitas *worker* habis, menyebabkan akses pengguna sah ke antarmuka web feeder menjadi macet dan menghasilkan *error* `502 Bad Gateway` saat diakses melalui proxy. Bukti: [Red Team SCN 03 Before](<redteam/Evidence-Logs/SCN 03-before hardening.jpeg>).

* **Tahap 2 — Detection Analysis:**
  Pada Wireshark (`NIC 3`, filter: `ip.src == 10.10.2.2 && tcp.dstport == 80`), Blue Team mengidentifikasi ratusan sesi koneksi TCP paralel yang terbuka secara bersamaan dari `10.10.2.2` dengan pengiriman header HTTP yang terputus-putus dan tanpa flag penutup `[FIN]`. Bukti: [Blue Team SCN-03](<blueteam/Evidence-Logs/Phase2-AfterAttack/SCN 03.jpeg>).

* **Tahap 3 — Defense Gap Analysis:**
  Berdasarkan audit Lynis (`HTTP-6640`) dan pemeriksaan konfigurasi Apache, ditemukan bahwa modul anti-DoS **`mod_evasive`** dan **`Fail2Ban`** belum terpasang (`Not Installed`), sementara nilai batas waktu default pada `mod_reqtimeout` (`header=20-40,minrate=500`) masih terlalu longgar untuk menahan serangan koneksi lambat. Bukti: [apache-dos-before](blueteam/Evidence-Logs/Phase2-AfterAttack/apache-dos-before.txt).

* **Tahap 4 — Mitigation & Hardening:**
  Blue Team menerapkan pertahanan berlapis pada peladen web dan firewall host:
  1. **Memperketat `mod_reqtimeout`** pada `/etc/apache2/mods-available/reqtimeout.conf`:
     ```apache
     <IfModule reqtimeout_module>
         RequestReadTimeout header=10-20,MinRate=500 body=10-20,MinRate=500
     </IfModule>
     ```
  2. **Instalasi & Konfigurasi `mod_evasive`** (`/etc/apache2/mods-available/evasive.conf`) untuk memblokir IP yang melakukan permintaan berlebih (`DOSPageCount 5`, `DOSSiteCount 50` per 1 detik, blokir selama `DOSBlockingPeriod 60` detik).
  3. **Aktivasi `Fail2Ban`** (`/etc/fail2ban/jail.d/apache-slowloris.conf`) dengan mengaktifkan jail `[apache-noscript]` dan `[apache-overflows]`.
  4. **Rate-Limiting Firewall UFW:** Menghapus aturan `80 ALLOW IN Anywhere` yang terlalu permisif dan menerapkan pembatasan laju koneksi:
     ```bash
     sudo ufw limit 80/tcp
     ```
     *(Mempertahankan sumber akses agar Management Zone `10.30.2.2` tetap dapat memantau layanan web).*

* **Tahap 5 — Retest & Verification:**
  Red Team mengulang serangan `python3 slowloris.py 10.20.2.2 -s 500` dari node Attacker (`10.10.2.2`):
  *Hasil Verifikasi:* Koneksi lambat diputus secara otomatis oleh peladen dan IP Attacker (`10.10.2.2`) langsung terkena pemblokiran/*rate-limiting* oleh sistem pertahanan target (terbukti ketika pengujian akses melalui proxy yang melewati node attacker menghasilkan `502 Bad Gateway` akibat koneksi dari IP attacker ditolak oleh target, sementara setelah skrip serangan dihentikan layanan kembali pulih secara normal). Bukti: [SCN 03-after hardening.jpeg](<redteam/Evidence-Logs/SCN 03-after hardening.jpeg>).

---

## 5. Kesimpulan Siklus Purple Team

Pelaksanaan siklus Purple Team Loop pada infrastruktur replika **Automatic Chicken Feeder** menunjukkan peningkatan ketahanan sistem secara terukur:

1. **Reduksi Permukaan Serangan (*Attack Surface*):** Konfigurasi firewall UFW dan penyembunyian banner layanan berhasil menutup akses SSH dari segmen luar serta menghilangkan kebocoran informasi versi perangkat lunak pada hasil pemindaian Nmap (`SCN-01`).
2. **Validasi Ketahanan Aplikasi & Pertahanan Berlapis:** Pengujian SQL Injection membuktikan bahwa penggunaan Prisma ORM melindungi lapisan database secara bawaan (`SCN-02`), sementara penerapan kombinasi `mod_reqtimeout`, `mod_evasive`, `Fail2Ban`, dan `ufw limit` berhasil memitigasi serangan *Layer 7 DoS* Slowloris dengan memutus koneksi lambat dan membatasi laju koneksi dari IP penyerang (`SCN-03`).
3. **Visibilitas Trafik Jaringan:** Arsitektur *port mirroring* (`G0/3` → `NIC 3`) memungkinkan tim pemantau menganalisis seluruh pola serangan—mulai dari paket `SYN` scan, *payload* HTTP mentah, hingga anomali koneksi TCP paralel—menggunakan Wireshark tanpa mengganggu operasional server target.





