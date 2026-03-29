# 🚀 ETH Price Alert Bot

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Binance API](https://img.shields.io/badge/Binance_API-F3BA2F?style=for-the-badge&logo=binance&logoColor=black)](https://binance-docs.github.io/apidocs/spot/en/)
[![Telegram Bot](https://img.shields.io/badge/Telegram_Bot-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots)

Sebuah aplikasi backend tangguh yang memantau harga Ethereum (ETH) secara real-time melalui API Binance dan mengirimkan notifikasi otomatis ke Telegram saat harga mencapai target tertentu.

---

## 💡 Fitur Utama
* **Real-Time Monitoring:** Mengambil data harga pasar terkini secara terus-menerus.
* **Automated Alerts:** Notifikasi instan ke chat Telegram pribadi Anda.
* **Type Safety:** Dibangun dengan **TypeScript** untuk meminimalisir bug dan memudahkan pemeliharaan kode.
* **Environment Security:** Menggunakan manajemen variabel lingkungan (.env) untuk melindungi API Keys.
* **Scalable Architecture:** Struktur folder yang rapi dan modular.

## 🛠️ Teknologi yang Digunakan
* **Bahasa:** TypeScript
* **Runtime:** Node.js
* **Library Utama:**
    * `axios` / `ws`: Untuk komunikasi data dengan Binance.
    * `dotenv`: Untuk keamanan kredensial.
    * `node-telegram-bot-api`: Untuk integrasi bot Telegram.
* **Environment:** Docker / Dev Containers (GitHub Codespaces).

## 📂 Struktur Proyek
```text
├── src/
│   ├── index.ts          # Titik masuk utama aplikasi
│   ├── services/         # Logika API Binance & Telegram🚀 Cara Menjalankan (Installation)
Clone Repositori:

Bash
git clone [https://github.com/antonigiawa83-dev/eth-price-alert.git](https://github.com/antonigiawa83-dev/eth-price-alert.git)
cd eth-price-alert
Instal Dependensi:

Bash
npm install
Konfigurasi API:
Salin file .env.example menjadi .env dan masukkan API Key Anda:

Bash
cp .env.example .env
Isi di dalam .env:

Cuplikan kode
TELEGRAM_TOKEN=123456:ABC-DEF_GHI
CHAT_ID=987654321
Jalankan Aplikasi:

Bash
npm run dev
🛡️ Standar Keamanan & Kode
Proyek ini mengikuti praktik terbaik pengembangan perangkat lunak:

Zero Hardcoding: Semua token rahasia disimpan di variabel lingkungan.

Clean Code: Penamaan variabel yang jelas dan dokumentasi fungsi yang rapi.

Version Control: Menggunakan Git untuk melacak setiap perubahan secara logis.

Author: Antoni Giawa


