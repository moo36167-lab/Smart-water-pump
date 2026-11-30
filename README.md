# Smart Water Pump & Energy Monitoring System

Website presentasi bilingual Indonesia–English dengan tema dark technology untuk GitHub Pages.

## Publish ke GitHub Pages
1. Buat repository GitHub baru, misalnya `smart-water-pump`.
2. Upload `index.html` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Setelah deploy selesai, website biasanya tersedia di `https://USERNAME.github.io/smart-water-pump/`.

## Membuka monitoring ESP32
Website ini memiliki tombol **Open Live Monitoring** yang membuka `http://192.168.4.1/`.

1. Hubungkan HP atau laptop ke Wi-Fi yang dipancarkan ESP32.
2. Pastikan perangkat sudah tersambung ke jaringan tersebut.
3. Buka website GitHub Pages dan tekan tombol **Open Live Monitoring**.

Alamat `192.168.4.1` adalah alamat lokal. Link hanya dapat diakses ketika perangkat berada pada jaringan Wi-Fi ESP32. Dashboard monitoring tetap disajikan oleh ESP32, sedangkan GitHub Pages menjadi media presentasi dan pintu masuk ke dashboard tersebut.

Catatan: tautan langsung tidak memerlukan API, CORS, atau perubahan firmware ESP32. Untuk akses dari luar jaringan lokal diperlukan solusi jaringan/cloud tersendiri.
