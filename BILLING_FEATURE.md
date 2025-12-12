# Fitur Penagihan Internet

## Deskripsi
Fitur penagihan ini dirancang untuk mengelola proses penagihan internet sesuai dengan struktur data yang terlihat di Excel. Fitur ini mencakup semua atribut yang diperlukan untuk proses penagihan yang lengkap.

## Fitur Utama

### 1. Data Penagihan Lengkap
- **Nama Pelanggan**: Informasi pelanggan yang ditagih
- **Kode Pembayaran**: Format YY/MM/DD untuk identifikasi pembayaran
- **Status Berlangganan**: Status aktif/non-aktif pelanggan
- **Jenis Paket**: Tipe paket internet (10M, 20M, dll)
- **Mulai Berlanggan**: Tanggal mulai berlangganan
- **Hari**: Durasi billing (default 30 hari)
- **Tagihan Bulan Ini**: Jumlah tagihan untuk bulan berjalan
- **Kekurangan Bulan Kemarin**: Sisa tagihan dari bulan sebelumnya
- **Potongan/Voucher**: Diskon yang diberikan
- **Total Tagihan**: Dihitung otomatis (Tagihan Bulan Ini + Kekurangan - Potongan)
- **Status Lunas**: Indikator apakah tagihan sudah dibayar
- **Jumlah Dibayar**: Total yang sudah dibayar
- **Sisa Tagihan**: Kekurangan yang masih harus dibayar

### 2. Perhitungan Otomatis
Formula perhitungan total tagihan:
```
Total Tagihan = Tagihan Bulan Ini + Kekurangan Bulan Kemarin - Potongan/Voucher
Sisa Tagihan = Total Tagihan - Jumlah Dibayar
```

### 3. Manajemen Pembayaran
- Form pembayaran untuk penagih
- Konfirmasi pembayaran dengan berbagai metode
- Update status pembayaran otomatis
- Riwayat pembayaran lengkap

### 4. Laporan dan Export
- Laporan penagihan berdasarkan periode
- Summary statistik (total, lunas, belum lunas, sisa)
- Export ke Excel/CSV
- Filter berdasarkan status pembayaran

## Struktur Database

### Tabel `bills` (Updated)
Kolom baru yang ditambahkan:
- `payment_code`: Kode pembayaran (YY/MM/DD)
- `subscription_status`: Status berlangganan
- `package_type`: Jenis paket
- `subscription_start_date`: Tanggal mulai berlangganan
- `billing_days`: Durasi billing
- `current_month_amount`: Tagihan bulan ini
- `previous_month_shortage`: Kekurangan bulan kemarin
- `discount_amount`: Potongan/voucher
- `amount_paid`: Jumlah yang sudah dibayar
- `remaining_balance`: Sisa tagihan
- `is_paid`: Status lunas (boolean)
- `payment_date`: Tanggal pembayaran

## Model dan Controller

### Bill Model
- Method `calculateTotalAmount()`: Hitung total tagihan
- Method `calculateRemainingBalance()`: Hitung sisa tagihan
- Method `updatePaymentStatus()`: Update status pembayaran
- Scope `paid()` dan `unpaid()`: Filter berdasarkan status
- Scope `forPeriod()`: Filter berdasarkan periode

### BillController
- `index()`: Tampilkan semua tagihan dengan filter
- `create()`: Form tambah tagihan
- `store()`: Simpan tagihan baru
- `show()`: Detail tagihan
- `edit()`: Form edit tagihan
- `update()`: Update tagihan
- `showPaymentForm()`: Form pembayaran
- `confirmPayment()`: Konfirmasi pembayaran
- `generateReport()`: Generate laporan

## Views

### 1. `bills/index.blade.php`
- Tabel data penagihan lengkap
- Summary cards (total, lunas, belum lunas, jatuh tempo)
- Filter berdasarkan status
- Action buttons untuk setiap tagihan

### 2. `bills/create.blade.php`
- Form tambah tagihan dengan semua field
- Preview perhitungan total
- Validasi input

### 3. `bills/show.blade.php`
- Detail lengkap tagihan
- Informasi pelanggan dan paket
- Rincian perhitungan tagihan
- Riwayat pembayaran
- Action buttons

### 4. `bills/payment-form.blade.php`
- Form pembayaran untuk penagih
- Informasi tagihan
- Validasi jumlah pembayaran
- Ringkasan pembayaran

### 5. `bills/report.blade.php`
- Laporan berdasarkan periode
- Summary statistik
- Export ke Excel
- Tabel laporan lengkap

## Routes

### Admin Routes
```php
Route::resource('bills', BillController::class);
Route::get('bills/{bill}/payment-form', [BillController::class, 'showPaymentForm']);
Route::post('bills/{bill}/confirm-payment', [BillController::class, 'confirmPayment']);
Route::get('bills/report/generate', [BillController::class, 'generateReport']);
```

### Penagih Routes
```php
Route::get('/bills', [BillController::class, 'index']);
Route::get('/bills/{bill}', [BillController::class, 'show']);
Route::get('/bills/{bill}/payment-form', [BillController::class, 'showPaymentForm']);
Route::post('/bills/{bill}/confirm-payment', [BillController::class, 'confirmPayment']);
Route::get('/bills/report/generate', [BillController::class, 'generateReport']);
```

## Cara Penggunaan

### 1. Membuat Tagihan Baru
1. Login sebagai admin
2. Akses menu "Tagihan" → "Tambah Tagihan"
3. Isi form dengan data pelanggan dan informasi tagihan
4. Sistem akan menghitung total otomatis
5. Simpan tagihan

### 2. Proses Pembayaran
1. Login sebagai penagih
2. Akses daftar tagihan
3. Klik "Bayar" pada tagihan yang belum lunas
4. Isi form pembayaran
5. Konfirmasi pembayaran

### 3. Generate Laporan
1. Akses menu "Generate Laporan"
2. Pilih periode laporan
3. Klik "Generate Laporan"
4. Export ke Excel jika diperlukan

## Data Contoh
Seeder `BillingSeeder` telah dibuat untuk membuat data contoh dengan:
- 10 pelanggan dengan 3 bulan tagihan
- Variasi jenis paket (10M, 20M, 50M)
- Status pembayaran yang bervariasi
- Kekurangan bulan kemarin untuk beberapa pelanggan
- Potongan untuk beberapa pelanggan

## Testing
Untuk testing fitur:
1. Jalankan `php artisan db:seed --class=BillingSeeder`
2. Login sebagai admin atau penagih
3. Akses menu tagihan
4. Test semua fitur yang tersedia

Fitur penagihan ini sudah lengkap dan siap digunakan sesuai dengan kebutuhan yang terlihat di Excel.
