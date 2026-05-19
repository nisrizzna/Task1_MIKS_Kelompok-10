# Laporan Task 1 MIKS — Kelompok 10
## Implementasi Wazuh SIEM pada Infrastruktur Cloud Azure

---

## Anggota Kelompok

| Peran | Nama | NRP |
|---|---|---|
| **VM Manager** | Khairul | 5027241092 |
| **Agent Server** | Raya | 5027241041 |
| **Agent Networking** | Mamet | 5027241046 |
| **Penyerang (Red Team)** | Nisrina Bilqis | 5027241054 |

---

## VM Manager — Khairul (5027241092)

# Dokumentasi Peran Manajer — Implementasi Wazuh SIEM pada Infrastruktur Cloud Azure

Dokumentasi ini merangkum seluruh kontribusi teknis yang dijalankan oleh peran **Manajer** dalam simulasi _end-to-end_ keamanan siber kelompok. Cakupannya meliputi tiga fase utama: pra-serangan (deployment infrastruktur), simulasi serangan aktif (incident monitoring), dan pasca-serangan (pelaporan forensik). Seluruh sistem dibangun di atas platform **Microsoft Azure** dengan memanfaatkan kuota _student free tier_.

---

## 1. Fase Pra-Serangan — Deployment & Konfigurasi Infrastruktur

Fase ini adalah fondasi dari keseluruhan simulasi. Tanpa infrastruktur yang stabil, seluruh rangkaian pengujian tidak dapat berjalan. Berikut adalah langkah-langkah teknis yang dieksekusi:

### 1.1 Instalasi Wazuh Manager All-in-One

Instalasi dilakukan pada **Ubuntu Server 24.04 LTS** yang berjalan di Azure Virtual Machine. Pendekatan _All-in-One_ dipilih karena mengintegrasikan tiga komponen inti Wazuh—_Indexer_, _Manager_, dan _Dashboard_—dalam satu skrip instalasi tunggal, sehingga meminimalkan potensi kesalahan konfigurasi antar-komponen.

```bash
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash wazuh-install.sh -a
```

Setelah instalasi selesai (~15 menit), password administrator diambil dari arsip instalasi:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt | grep -A 1 "admin"
```

Verifikasi status ketiga service dilakukan untuk memastikan sistem berjalan normal:

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard
```

Output yang diharapkan: `active (running)` pada ketiga service tersebut.

### 1.2 Orkestrasi Jaringan — Azure Network Security Group (NSG)

Konfigurasi _firewall_ melalui Azure NSG merupakan langkah kritis yang menentukan apakah agen dan dashboard dapat berkomunikasi dengan Manager. Empat _inbound rule_ berikut dikonfigurasikan secara manual:

| Port | Protokol | Nama Rule | Fungsi |
|---|---|---|---|
| **22** | TCP | `SSH-Admin` | Akses administratif jarak jauh via SSH |
| **443** | TCP | `WazuhDashboard` | Akses Wazuh Web UI melalui HTTPS |
| **1514** | TCP | `WazuhAgentComm` | Jalur pengiriman data log dari agen ke Manager |
| **1515** | TCP | `WazuhAgentReg` | Jalur registrasi otomatis agen baru |

> **Catatan Penting — Protokol 1514:** Setelah pengujian konektivitas awal, ditemukan bahwa port 1514 memerlukan protokol **TCP** (bukan UDP seperti yang sering tercantum di dokumentasi lama). Penyesuaian ini dilakukan setelah diagnosa menggunakan `netcat (nc)` dan `ss`.

### 1.3 Troubleshooting — Network Misconfiguration

Selama proses konfigurasi NSG, terjadi _incident_ kecil berupa kesalahan pengisian field **Source Port Range** pada aturan port 443. Akibatnya, dashboard tidak dapat diakses dari jaringan eksternal. Masalah ini didiagnosis dan diselesaikan dengan:

1. Memeriksa log koneksi di sisi server menggunakan `ss -tlnp`
2. Memverifikasi aturan NSG yang aktif di Azure Portal
3. Memperbaiki _Source Port Range_ dari nilai spesifik menjadi wildcard `*` (izinkan semua sumber)

Setelah perbaikan, akses dashboard berhasil diverifikasi dari seluruh anggota tim menggunakan browser masing-masing.

---

## 2. Fase Simulasi Serangan — Real-Time Incident Monitoring & Analysis

Fase ini adalah inti dari tugas: membuktikan bahwa Wazuh mampu mendeteksi serangan yang disimulasikan secara nyata.

### 2.1 Monitoring Real-Time via Dashboard

Selama pengujian berlangsung, pemantauan dilakukan secara aktif melalui dua menu utama Wazuh Dashboard:

- **Overview:** Menampilkan ringkasan jumlah event, distribusi keparahan, dan grafik tren trafik secara _live_.
- **Security Events:** Menyaring alert berdasarkan agen sumber, tingkat keparahan, dan jenis serangan.

Lonjakan tajam pada grafik event menjadi indikator visual pertama bahwa serangan sedang berlangsung.

### 2.2 Validasi Alert Serangan

Dua jenis serangan divalidasi keberhasilannya melalui Dashboard:

**a. SYN Flood (Layer 4) — dieksekusi menggunakan `hping3`**

```bash
# Dijalankan dari mesin penyerang
sudo hping3 -S --flood -V -p 80 [IP_AGENT_TARGET]
```

Alert yang diharapkan muncul di Wazuh dengan kategori anomali jaringan dan lonjakan koneksi TCP setengah-terbuka (_half-open_).

**b. HTTP Flood (Layer 7) — dieksekusi menggunakan `apache2-utils (ab)`**

```bash
# Simulasi 100.000 request dengan 500 koneksi paralel
ab -n 100000 -c 500 http://[IP_AGENT_TARGET]/
```

Alert yang diharapkan muncul berdasarkan pembacaan log akses Nginx (`/var/log/nginx/access.log`) oleh agen, yang kemudian diteruskan ke Manager sebagai event mencurigakan.

### 2.3 Analisis Log Komparatif

Selain mendeteksi serangan, dilakukan juga analisis terhadap efektivitas mekanisme pertahanan yang dipasang oleh agen (`nira-agent`), khususnya:

- **SYN Cookies:** Mekanisme kernel Linux untuk menangani _SYN Flood_ tanpa menghabiskan resource _backlog_ koneksi.
- **iptables Rate-Limiting:** Aturan firewall yang membatasi jumlah koneksi baru per detik dari satu IP sumber.

Perbandingan jumlah alert sebelum dan sesudah pertahanan diaktifkan dicatat sebagai data kuantitatif dalam laporan kelompok.

---

## 3. Fase Pasca-Serangan — Forensik Digital & Dokumentasi

Fase terakhir memastikan semua bukti teknis tersedia dalam format yang dapat diverifikasi oleh dosen atau asisten laboratorium.

### 3.1 Ekspor Log sebagai Bukti Forensik

Ekstraksi log dilakukan melalui menu **Discover** pada Wazuh Dashboard:

1. Filter event berdasarkan rentang waktu serangan
2. Pilih kolom relevan: `timestamp`, `agent.name`, `rule.description`, `rule.level`, `data.srcip`
3. Ekspor dalam format **CSV** untuk dijadikan lampiran laporan

Data CSV ini berfungsi sebagai _chain of custody_ digital yang membuktikan kejadian serangan terekam oleh sistem SIEM.

### 3.2 Penyusunan Baseline Keamanan

Dokumentasi _baseline_ dibuat dengan membandingkan dua kondisi:

- **Baseline Normal:** Volume event per menit saat tidak ada aktivitas serangan (~5–15 event/menit dari aktivitas rutin sistem)
- **Baseline Saat Serangan:** Volume event per menit selama SYN Flood dan HTTP Flood berlangsung (lonjakan hingga ribuan event/menit)

Perbandingan ini menjadi dasar analisis _logging density_ dan membuktikan bahwa sistem berhasil mendeteksi anomali secara signifikan.

---

## 4. Teknologi & Tools yang Digunakan

| Kategori | Tools |
|---|---|
| **SIEM / Monitoring** | Wazuh Manager & Dashboard v4.9.2 |
| **Cloud Platform** | Microsoft Azure (VM, NSG, VNet) |
| **Diagnostik Jaringan** | `netcat (nc)`, `ss`, `curl`, `ufw`, `systemctl` |
| **Simulasi Serangan** | `hping3` (SYN Flood), `apache2-utils/ab` (HTTP Flood) |
| **OS** | Ubuntu Server 24.04 LTS |

---

## 5. Key Performance Indicators (KPI)

### ✅ Zero Downtime on Manager

Server monitoring utama tetap _online_ dan tidak mengalami _crash_ selama keseluruhan sesi pengujian. Hal ini membuktikan bahwa spesifikasi VM (2 vCPU, 4 GB RAM) cukup untuk menangani beban log dari seluruh agen secara bersamaan.

### ✅ 100% Agent Visibility

Seluruh agen kelompok (`raya-agent`, `mamet-agent`) berhasil terhubung dan menampilkan status **Active** di Wazuh Dashboard. Distribusi log dari kedua agen berjalan proporsional tanpa ada bottleneck jaringan yang berarti.

### ✅ Forensic Readiness

Seluruh aktivitas serangan—mulai dari SYN Flood hingga HTTP Flood—terekam dengan sempurna di menu **Discover**. Data siap diekspor menjadi laporan visual yang valid dan dapat diaudit kapan saja.

---

## Agent Server — Raya (5027241041)

# Dokumentasi Implementasi Wazuh Agent pada Infrastruktur Cloud (Azure)

Dokumentasi ini menjelaskan langkah-langkah teknis dalam melakukan instalasi, konfigurasi, dan pengujian **Wazuh Agent** pada server Ubuntu (Azure VM) agar terhubung secara real-time ke **Wazuh Manager**.

## 1. Persiapan Lingkungan

- **Platform:** Microsoft Azure
- **Hostname:** `raya-agent`
- **Sistem Operasi:** Ubuntu 22.04 LTS
- **Alamat IP Manager:** `57.155.2.216`

## 2. Instalasi Wazuh Agent

Proses instalasi dilakukan menggunakan package manager `apt`. Pada tahap ini, variabel environment `WAZUH_MANAGER` didefinisikan agar agent mengetahui alamat tujuan Manager sejak awal proses instalasi.

```bash
sudo WAZUH_MANAGER='57.155.2.216' apt-get install wazuh-agent -y
```

*Hasil: Package `wazuh-agent` berhasil diunduh dan dipasang pada sistem.*

## 3. Konfigurasi Endpoint Monitoring

Setelah instalasi, dilakukan penyesuaian pada file konfigurasi utama untuk memastikan Agent mengirimkan data log yang relevan (seperti log Nginx dan log autentikasi).

1. **Akses File Konfigurasi:**

```bash
sudo nano /var/ossec/etc/ossec.conf
```

2. **Verifikasi Alamat Manager:** Memastikan tag `<address>` berisi IP Manager yang benar.

3. **Monitoring Log Nginx:** Menambahkan blok konfigurasi untuk memantau akses web:

```xml
<localfile>
  <log_format>apache</log_format>
  <location>/var/log/nginx/access.log</location>
</localfile>
```

## 4. Verifikasi dan Aktivasi Service

Langkah ini dilakukan untuk memastikan konfigurasi sudah benar (valid) sebelum service dijalankan secara permanen.

- **Pengecekan Konfigurasi:**

```bash
sudo /var/ossec/bin/wazuh-agentd -t
```

*(Output kosong menunjukkan konfigurasi valid).*

- **Menjalankan Service:**

```bash
sudo systemctl enable wazuh-agent
sudo systemctl restart wazuh-agent
```

## 5. Monitoring Koneksi & Log Real-time

Untuk memastikan Agent telah berkomunikasi dengan Manager, dilakukan pemantauan pada file log internal Agent (`ossec.log`).

```bash
sudo tail -n 20 /var/ossec/logs/ossec.log
```

**Indikator Sukses:** Munculnya pesan `INFO: Connected to the server` yang menandakan _handshake_ antara Agent dan Manager berhasil.

## 6. Pengujian Deteksi Serangan (Simulasi)

Untuk menguji efektivitas monitoring, dilakukan simulasi serangan dari sisi eksternal (Attacker):

1. **Reconnaissance:** Pemindaian port menggunakan `nmap`.
2. **Intrusion Attempt:** Serangan Brute Force SSH menggunakan `hydra`.
3. **Vulnerability Scan:** Pemindaian celah keamanan web menggunakan `nikto`.

**Hasil:** Dashboard Wazuh Manager berhasil menampilkan alert keamanan (Level 5 hingga Level 10) yang bersumber dari `raya-agent`.

---

## Agent Networking — Mamet (5027241046)

# Dokumentasi Implementasi Wazuh Agent & Persiapan Simulasi Serangan (Azure VM)

Dokumentasi ini menjelaskan langkah-langkah teknis dalam melakukan instalasi, penanganan kendala versi (_version mismatch_), konfigurasi, hingga persiapan _tooling_ serangan pada server target (`mamet-agent`) di platform Microsoft Azure.

## 1. Persiapan Lingkungan

- **Platform:** Microsoft Azure
- **Nama Virtual Machine (Hostname):** `mamet-agent`
- **Sistem Operasi:** Ubuntu 24.04.4 LTS
- **IP Public VM Agent:** `104.214.176.90`
- **Versi Wazuh Manager (Pusat):** v4.9.0

## 2. Instalasi dan Manajemen Repositori Wazuh

Proses awal dilakukan dengan mendaftarkan kunci keamanan (GPG Key) dan repositori resmi Wazuh ke dalam sistem operasi Ubuntu guna memastikan paket yang diunduh valid.

1. **Menambahkan GPG Key resmi Wazuh:**

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && \
  sudo chmod 644 /usr/share/keyrings/wazuh.gpg
```

2. **Mendaftarkan Repositori Wazuh v4.x:**

```bash
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  | sudo tee -a /etc/apt/sources.list.d/wazuh.list
```

3. **Sinkronisasi Indeks Paket:**

```bash
sudo apt-get update
```

## 3. Penanganan Kendala Kompatibilitas Versi (Downgrade)

Pada instalasi pertama, sistem otomatis mengunduh Wazuh Agent versi terbaru (v4.14.5). Hal ini menyebabkan Agen tidak terdeteksi di dashboard pusat karena **Wazuh Agent tidak boleh memiliki versi lebih tinggi dari Wazuh Manager (v4.9.0)**.

Langkah resolusi yang dilakukan:

1. **Menghapus total (Purge) Agen v4.14.5:**

```bash
sudo apt-get remove --purge wazuh-agent -y
sudo apt-get autoremove -y
```

2. **Menginstal ulang Agen dengan versi spesifik (v4.9.0):**

```bash
sudo apt-get install wazuh-agent=4.9.0-1 -y
```

**Hasil:** Paket `wazuh-agent` berhasil diturunkan (_downgrade_) ke versi 4.9.0 agar kompatibel dengan Manager milik kelompok.

## 4. Konfigurasi Endpoint Monitoring

Agar Agen dapat mengenali server pusat, dilakukan konfigurasi pada file `ossec.conf` untuk mengarahkan pengiriman log data.

1. **Akses File Konfigurasi:**

```bash
sudo nano /var/ossec/etc/ossec.conf
```

2. **Modifikasi Blok `<client>`:** Mengubah parameter `MANAGER_IP` di dalam tag `<address>` dengan IP Public milik server Wazuh Manager kelompok.

```xml
<client>
  <server>
    <address>[IP_PUBLIC_WAZUH_MANAGER_TEMAN]</address>
    <port>1514</port>
    <protocol>tcp</protocol>
  </server>
</client>
```

## 5. Aktivasi dan Verifikasi Status Service

Langkah ini dilakukan untuk mendaftarkan service ke sistem dan memastikan Agen berjalan di latar belakang (_background_) tanpa mengalami _crash_.

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

- **Pengecekan Status Kerja Service:**

```bash
sudo systemctl status wazuh-agent
```

**Indikator Sukses (Output Terminal):**

```
● wazuh-agent.service - Wazuh agent
     Loaded: loaded (/usr/lib/systemd/system/wazuh-agent.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-05-18 16:02:27 UTC; 2s ago
     Process: 7288 ExecStart=/usr/bin/env /var/ossec/bin/wazuh-control start (code=exited, status=0/SUCCESS)
```

*Status menunjukkan **active (running)** dan log internal mengonfirmasi inisialisasi **Wazuh v4.9.0** sukses.*

---

## Penyerang (Red Team) — Nisrina Bilqis (5027241054)

## Persiapan Simulasi Serangan (Red Team Role)

Membuat script attack:

```bash
nano attack.sh
```

Isi script:

```bash
#!/bin/bash

RAYA_IP="104.208.86.68"    # raya-agent (server)
MAMET_IP="104.214.176.90"  # mamet-agent (network)

echo "===== SOC LAB - Attacker Script ====="
echo "Target 1 (raya-agent): $RAYA_IP"
echo "Target 2 (mamet-agent): $MAMET_IP"
echo ""

# === 1. SYN FLOOD ===
echo "[*] Memulai SYN Flood ke raya-agent (30 detik)..."
sudo timeout 30 hping3 -S --flood -V -p 80 $RAYA_IP &
sleep 32
echo "[+] SYN Flood selesai"

# === 2. UDP FLOOD ===
echo "[*] Memulai UDP Flood ke mamet-agent (30 detik)..."
sudo timeout 30 hping3 --udp --flood -V -p 53 $MAMET_IP &
sleep 32
echo "[+] UDP Flood selesai"

# === 3. ICMP FLOOD ===
echo "[*] Memulai ICMP Flood ke raya-agent (30 detik)..."
sudo timeout 30 hping3 --icmp --flood -V $RAYA_IP &
sleep 32
echo "[+] ICMP Flood selesai"

# === 4. HTTP FLOOD (sesuai laporan) ===
echo "[*] Memulai HTTP Flood ke raya-agent..."
ab -n 10000 -c 100 http://$RAYA_IP/
echo "[+] HTTP Flood selesai"

echo ""
echo "===== Semua serangan selesai ====="
```

---

## Dokumentasi Screenshot

### Spesifikasi VM Wazuh Manager (Irul)

![Spesifikasi VM Wazuh Manager](images/image1.png)

![VM Overview](images/image12.png)

![VM Detail](images/image3.png)

### Tampilan Dashboard Wazuh Sebelum Diserang

![Dashboard Wazuh Sebelum Serangan](images/image2.png)

![Dashboard Overview Normal](images/image5.png)

### Tampilan Dashboard saat Agent Networking (Mamet) Diserang

![Dashboard Agent Networking Diserang](images/image6.png)

### Tampilan Dashboard saat Agent Server (Raya) Diserang

![Dashboard Agent Server Diserang](images/image7.png)

### Tampilan Dashboard Wazuh Setelah Penyerangan Selesai

![Dashboard Setelah Serangan](images/image10.png)

### Hasil Filtering Logging Agent Networking (Mamet) saat Diserang

![Filtering Log Agent Networking](images/image9.png)

### Hasil Filtering Logging Agent Web Server (Raya) saat Diserang

![Filtering Log Agent Web Server](images/image11.png)

### Hasil Vulnerability Detection untuk Agent Web Server (raya)

![Vulnerability Detection Raya](images/image4.png)

### Hasil Vulnerability Detection untuk Agent Web Networking (mamet)

![Vulnerability Detection Mamet](images/image8.png)
