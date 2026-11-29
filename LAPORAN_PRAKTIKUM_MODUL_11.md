# LAPORAN PRAKTIKUM PENGEMBANGAN APLIKASI WEB
## MODUL 11: DATABASE TAHAP DASAR DI LARAVEL 13

---

* **Mata Kuliah:** Pengembangan Aplikasi Web
* **Program Studi:** S1 Sistem Informasi
* **Institusi:** Telkom University Surabaya
* **Penyusun Modul:** Purnama Anaking, S.Kom., M.Kom.
* **Tahun Akademik:** 2026/2027

---

### Identitas Mahasiswa
* **Nama:** Patrik Dede Daul
* **NIM:** 108052500032
* **Kelas:** SI-48-02
* **Repository GitHub:** [https://github.com/patrikdededaul/modul11-laravel-database](https://github.com/patrikdededaul/modul11-laravel-database)

---

## DAFTAR ISI
1. [Bab 2: Persiapan Project](#bab-2-persiapan-project)
2. [Bab 3: Database dan Konfigurasi](#bab-3-database-dan-konfigurasi)
   - 3.1 Langkah Pengerjaan
   - 3.2 Jawaban Pertanyaan Bab 3
3. [Bab 4: Membuat Tabel dengan Migration](#bab-4-membuat-tabel-dengan-migration)
   - 4.1 Langkah Pengerjaan & Kode Program
   - 4.2 Jawaban Pertanyaan Bab 4
4. [Bab 5: Mengisi Data Awal dengan Seeder](#bab-5-mengisi-data-awal-dengan-seeder)
   - 5.1 Langkah Pengerjaan & Kode Program
   - 5.2 Jawaban Pertanyaan Bab 5
5. [Bab 6: Menampilkan List Data (Raw SQL Query)](#bab-6-menampilkan-list-data-raw-sql-query)
   - 6.1 Langkah Pengerjaan & Kode Program
   - 6.2 Jawaban Pertanyaan Bab 6
6. [Bab 7: Menambah Data (Insert)](#bab-7-menambah-data-insert)
   - 7.1 Langkah Pengerjaan & Kode Program
   - 7.2 Jawaban Pertanyaan Bab 7
7. [Bab 8: Menampilkan Detail Data](#bab-8-menampilkan-detail-data)
   - 8.1 Langkah Pengerjaan & Kode Program
   - 8.2 Jawaban Pertanyaan Bab 8
8. [Bab 9: Menghapus Data](#bab-9-menghapus-data)
   - 9.1 Langkah Pengerjaan & Kode Program
   - 9.2 Jawaban Pertanyaan Bab 9
9. [Bab 11: Tugas Praktikum & Implementasi Lengkap](#bab-11-tugas-praktikum--implementasi-lengkap)
   - 9.1 Tugas 2: Fitur Edit & Update Employee
   - 9.2 Tugas 3: Konversi Seluruh Raw SQL ke Query Builder
   - 9.3 Kode Akhir EmployeeController.php
   - 9.4 Kode View employee/edit.blade.php
10. [Daftar Periksa Sebelum Mengumpulkan](#daftar-periksa-sebelum-mengumpulkan)

---

## Bab 2: Persiapan Project

### 2.1 Salin Project dan Arahkan Halaman Utama
Project Modul 10 disalin ke folder baru bernama `modul11` tanpa menyertakan folder `.git` lama. Selanjutnya, route utama (`/`) di file `routes/web.php` diarahkan langsung ke daftar karyawan (`/employees`):

```php
// routes/web.php
<?php

use App\Http\Controllers\EmployeeController;
use App\Http\Controllers\HomeController;
use App\Http\Controllers\ProfileController;
use Illuminate\Support\Facades\Route;

Route::redirect('/', '/employees');

Route::get('home', [HomeController::class, 'index'])->name('home');
Route::get('profile', ProfileController::class)->name('profile');
Route::resource('employees', EmployeeController::class);
```

---

## Bab 3: Database dan Konfigurasi

### 3.1 Langkah Pengerjaan
1. Memastikan service database MySQL aktif pada port 3306.
2. Membuat database baru bernama `data_master` melalui SQL console / phpMyAdmin:
   ```sql
   CREATE DATABASE IF NOT EXISTS data_master;
   ```
3. Mengatur file `.env` pada project `modul11` agar terhubung ke database `data_master`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=data_master
   DB_USERNAME=root
   DB_PASSWORD=
   ```
4. Memeriksa ringkasan koneksi menggunakan perintah:
   ```bash
   php artisan db:show
   ```
   **Output:**
   ```text
    MySQL .. 8.4.3
    Connection .. mysql
    Database .. data_master
    Host .. 127.0.0.1
    Port .. 3306
    Username .. root
    Open Connections .. 1
   ```

### 3.2 Jawaban Pertanyaan 3.5

#### 1. Jelaskan dan dokumentasikan setiap langkah yang Anda kerjakan pada bab ini.
* **Langkah 1 (Menjalankan Database Server):** Menjalankan server MySQL pada port default 3306.
* **Langkah 2 (Pembuatan Database):** Membuat database baru dengan nama `data_master` yang akan dijadikan basis data utama untuk entitas karyawan dan posisi.
* **Langkah 3 (Konfigurasi `.env`):** Pada file `.env`, parameter `DB_CONNECTION` diganti dari `sqlite` menjadi `mysql`. Selanjutnya komentar pada `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD` dibuka dan disesuaikan dengan kredensial server lokal.
* **Langkah 4 (Verifikasi Koneksi):** Menjalankan `php artisan db:show` untuk memvalidasi bahwa koneksi dari Laravel ke MySQL berhasil terhubung ke database `data_master`.

#### 2. Jelaskan arti setiap variabel DB_* pada file .env. Mengapa DB_CONNECTION harus diubah, padahal yang dipakai adalah database bernama data_master?
* **Arti variabel:**
  * `DB_CONNECTION`: Menentukan driver / sistem manajemen basis data yang digunakan Laravel (misalnya: `mysql`, `sqlite`, `mariadb`, `pgsql`, `sqlsrv`).
  * `DB_HOST`: Alamat host atau IP dari database server (misal: `127.0.0.1` atau `localhost`).
  * `DB_PORT`: Nomor port TCP yang digunakan untuk koneksi ke database (standar MySQL adalah `3306`).
  * `DB_DATABASE`: Nama database yang diakses pada server basis data (dalam kasus ini `data_master`).
  * `DB_USERNAME`: Akun pengguna (username) untuk masuk ke database (default: `root`).
  * `DB_PASSWORD`: Kata sandi pengguna database (default instalasi lokal kosong).
* **Mengapa DB_CONNECTION harus diubah ke `mysql`?**
  Pada Laravel 13, nilai bawaan `DB_CONNECTION` adalah `sqlite`. Jika hanya `DB_DATABASE=data_master` yang diubah tanpa mengganti `DB_CONNECTION=mysql`, Laravel tetap menggunakan driver SQLite dan memperlakukan `data_master` sebagai nama file database lokal di disk (`database/data_master`). Akibatnya, Laravel akan melempar error:
  `Database file at path [data_master] does not exist`.
  Oleh karena itu, `DB_CONNECTION` wajib disetel ke `mysql`.

---

## Bab 4: Membuat Tabel dengan Migration

### 4.1 Langkah Pengerjaan & Kode Program

#### 1. Migration Tabel `positions`
Dibuat dengan perintah:
```bash
php artisan make:migration create_positions_table
```
Isi file migration `create_positions_table.php`:
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('positions', function (Blueprint $table) {
            $table->id();
            $table->string('code');
            $table->string('name');
            $table->string('description');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('positions');
    }
};
```

#### 2. Migration Tabel `employees`
Dibuat setelah migration positions dengan perintah:
```bash
php artisan make:migration create_employees_table
```
Isi file migration `create_employees_table.php`:
```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('employees', function (Blueprint $table) {
            $table->id();
            $table->string('firstname');
            $table->string('lastname')->nullable();
            $table->string('email')->unique();
            $table->integer('age');
            $table->foreignId('position_id')->constrained();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('employees');
    }
};
```

#### 3. Menjalankan Migration
```bash
php artisan migrate
```
**Output terminal:**
```text
Creating migration table .. DONE
0001_01_01_000000_create_users_table ........ DONE
0001_01_01_000001_create_cache_table ........ DONE
0001_01_01_000002_create_jobs_table ......... DONE
2026_11_23_020349_create_positions_table .... DONE
2026_11_23_020409_create_employees_table .... DONE
```

### 4.2 Jawaban Pertanyaan 4.6

#### 1. Jelaskan dan dokumentasikan setiap kode program yang Anda kerjakan pada bab ini.
* Skema tabel `positions` menyimpan data jabatan: `code` (kode posisi), `name` (nama posisi), `description` (deskripsi), serta timestamp audit (`created_at` dan `updated_at`).
* Skema tabel `employees` menyimpan data karyawan: `firstname`, `lastname` yang bersifat opsional (`nullable()`), `email` dengan indeks unik (`unique()`), `age` (umur bertipe integer), dan `position_id` yang terhubung ke tabel `positions` sebagai *foreign key* menggunakan method `foreignId('position_id')->constrained()`.

#### 2. Apa fungsi method up() dan down() pada file migration? Kapan method down() dijalankan?
* **Method `up()`:** Berfungsi untuk menerapkan atau mengeksekusi perubahan skema basis data, seperti membuat tabel baru (`Schema::create`), menambahkan kolom, atau membuat constraint index dan foreign key saat perintah `php artisan migrate` dijalankan.
* **Method `down()`:** Berfungsi untuk membatalkan (*rollback* / membalikkan) seluruh perubahan yang telah dieksekusi oleh method `up()`, misalnya menghapus tabel (`Schema::dropIfExists`).
* **Kapan `down()` dijalankan?** Method `down()` dieksekusi ketika pengembang menjalankan perintah rollback, seperti `php artisan migrate:rollback`, `php artisan migrate:reset`, atau `php artisan migrate:refresh`.

#### 3. Tunjukkan struktur tabel employees di phpMyAdmin (tab Structure), termasuk foreign key position_id.
Struktur tabel `employees` pada database `data_master`:

| Column | Type | Null | Key | Default | Extra |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | bigint unsigned | NO | PRI | NULL | auto_increment |
| `firstname` | varchar(255) | NO | | NULL | |
| `lastname` | varchar(255) | YES | | NULL | |
| `email` | varchar(255) | NO | UNI | NULL | |
| `age` | int | NO | | NULL | |
| `position_id` | bigint unsigned | NO | MUL | NULL | |
| `created_at` | timestamp | YES | | NULL | |
| `updated_at` | timestamp | YES | | NULL | |

**Constraint Foreign Key:**
```sql
CONSTRAINT `employees_position_id_foreign` 
FOREIGN KEY (`position_id`) REFERENCES `positions` (`id`)
```

---

## Bab 5: Mengisi Data Awal dengan Seeder

### 5.1 Langkah Pengerjaan & Kode Program

#### 1. Pembuatan Seeder
```bash
php artisan make:seeder PositionSeeder
php artisan make:seeder EmployeeSeeder
```

#### 2. File `database/seeders/PositionSeeder.php`
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;

class PositionSeeder extends Seeder
{
    public function run(): void
    {
        DB::table('positions')->insert([
            [
                'code' => 'FE',
                'name' => 'Front End Developer',
                'description' => 'Front End Developer'
            ],
            [
                'code' => 'BE',
                'name' => 'Back End Developer',
                'description' => 'Back End Developer'
            ],
            [
                'code' => 'SA',
                'name' => 'System Analist',
                'description' => 'System Analist'
            ],
        ]);
    }
}
```

#### 3. File `database/seeders/EmployeeSeeder.php`
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;

class EmployeeSeeder extends Seeder
{
    public function run(): void
    {
        DB::table('employees')->insert([
            [
                'firstname' => 'Purnama',
                'lastname' => 'Anaking',
                'email'=> 'purnama.anaking@gmail.com',
                'age' => 20,
                'position_id' => 1
            ],
            [
                'firstname' => 'Adzanil',
                'lastname' => 'Rachmadhi',
                'email'=> 'adzanil.rachmadhi@gmail.com',
                'age' => 25,
                'position_id' => 2
            ],
            [
                'firstname' => 'Berlian',
                'lastname' => 'Rahmy',
                'email'=> 'berlian.rahmy@gmail.com',
                'age' => 23,
                'position_id' => 3
            ],
        ]);
    }
}
```

#### 4. Registrasi Seeder di `database/seeders/DatabaseSeeder.php`
```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        $this->call([
            PositionSeeder::class,
            EmployeeSeeder::class
        ]);
    }
}
```

#### 5. Eksekusi Seeder
```bash
php artisan db:seed
```
**Output terminal:**
```text
Database\Seeders\PositionSeeder .. DONE
Database\Seeders\EmployeeSeeder .. DONE
```

### 5.2 Jawaban Pertanyaan 5.5

#### 1. Jelaskan dan dokumentasikan setiap kode program yang Anda kerjakan pada bab ini.
* `PositionSeeder`: Mengisi tabel `positions` dengan 3 data jabatan standar menggunakan metode `DB::table('positions')->insert([...])`.
* `EmployeeSeeder`: Mengisi tabel `employees` dengan 3 data karyawan awal yang masing-masing merujuk ke `position_id` 1, 2, dan 3.
* `DatabaseSeeder`: Mengorkestrasi pemanggilan kedua seeder melalui method `$this->call([...])`.

#### 2. Apa yang terjadi jika urutan PositionSeeder dan EmployeeSeeder di dalam call() ditukar? Coba, lalu jelaskan hasilnya.
* Jika urutannya ditukar menjadi:
  ```php
  $this->call([
      EmployeeSeeder::class,
      PositionSeeder::class
  ]);
  ```
  maka saat `php artisan db:seed` dijalankan, eksekusi akan **GAGAL** dan menimbulkan error:
  `SQLSTATE[23000]: Integrity constraint violation: 1452 Cannot add or update a child row: a foreign key constraint fails (data_master.employees, CONSTRAINT employees_position_id_foreign FOREIGN KEY (position_id) REFERENCES positions (id))`
* **Penjelasan:** Tabel `employees` memiliki relasi foreign key ke tabel `positions`. Jika `EmployeeSeeder` berjalan saat tabel `positions` masih kosong, maka `position_id` bernilai 1, 2, atau 3 belum ada di tabel induk. Database MySQL secara ketat menolak operasi tersebut untuk menjaga *referential integrity*.

---

## Bab 6: Menampilkan List Data (Raw SQL Query)

### 6.1 Langkah Pengerjaan & Kode Program

#### 1. Method `index()` di `EmployeeController.php` (Raw SQL Awal)
```php
use Illuminate\Support\Facades\DB;

public function index()
{
    $pageTitle = 'Employee List';

    // RAW SQL QUERY
    $employees = DB::select('
        select *, employees.id as employee_id, positions.name as position_name
        from employees
        left join positions on employees.position_id = positions.id
    ');

    return view('employee.index', [
        'pageTitle' => $pageTitle,
        'employees' => $employees
    ]);
}
```

#### 2. Modifikasi Table di `resources/views/employee/index.blade.php`
```html
<table class="table table-bordered table-hover table-striped mb-0 bg-white">
    <thead>
        <tr>
            <th>First Name</th>
            <th>Last Name</th>
            <th>Email</th>
            <th>Age</th>
            <th>Position</th>
            <th></th>
        </tr>
    </thead>
    <tbody>
        @foreach ($employees as $employee)
            <tr>
                <td>{{ $employee->firstname }}</td>
                <td>{{ $employee->lastname }}</td>
                <td>{{ $employee->email }}</td>
                <td>{{ $employee->age }}</td>
                <td>{{ $employee->position_name }}</td>
                <td>
                    <div class="d-flex">
                        <a href="{{ route('employees.show', ['employee' => $employee->employee_id]) }}" class="btn btn-outline-dark btn-sm me-2"><i class="bi-person-lines-fill"></i></a>
                        <a href="{{ route('employees.edit', ['employee' => $employee->employee_id]) }}" class="btn btn-outline-dark btn-sm me-2"><i class="bi-pencil-square"></i></a>
                        <div>
                            <form action="{{ route('employees.destroy', ['employee' => $employee->employee_id]) }}" method="POST">
                                @csrf
                                @method('delete')
                                <button type="submit" class="btn btn-outline-dark btn-sm me-2"><i class="bi-trash"></i></button>
                            </form>
                        </div>
                    </div>
                </td>
            </tr>
        @endforeach
    </tbody>
</table>
```

### 6.2 Jawaban Pertanyaan 6.4

#### 1. Jelaskan dan dokumentasikan setiap kode program yang Anda kerjakan pada bab ini.
* Pada controller, query SQL `DB::select(...)` menggabungkan data dari tabel `employees` dan `positions` menggunakan relasi `LEFT JOIN`. Diberikan alias `employees.id as employee_id` dan `positions.name as position_name` agar tidak terjadi tabrakan nama kolom `id`.
* Data array objek hasil query dikirim ke view `employee.index` dan dirender secara dinamis melalui iterasi direktif `@foreach`.

#### 2. Apa perbedaan left join dan join (inner join)? Kapan hasil keduanya berbeda?
* **`INNER JOIN` (atau `JOIN`):** Hanya menampilkan data yang memiliki kecocokan (match) di kedua tabel yang digabungkan. Jika ada data karyawan yang `position_id`-nya tidak cocok dengan id di tabel positions (atau bernilai NULL), baris karyawan tersebut tidak akan ditampilkan.
* **`LEFT JOIN`:** Menampilkan seluruh baris dari tabel sebelah kiri (`employees`), dan mencocokkan baris dari tabel sebelah kanan (`positions`). Jika tidak ditemukan kecocokan di tabel kanan, kolom posisi akan berisi `NULL`, namun karyawan tersebut **tetap ditampilkan**.
* **Kapan hasilnya berbeda?** Hasilnya berbeda ketika ada karyawan yang belum memiliki posisi atau nilai `position_id` tidak ada di tabel `positions`. Pada `INNER JOIN`, karyawan tersebut hilang dari tabel, sedangkan pada `LEFT JOIN`, karyawan tersebut tetap muncul dengan posisi kosong/NULL.

---

## Bab 7: Menambah Data (Insert)

### 7.1 Langkah Pengerjaan & Kode Program

#### 1. Method `create()` di `EmployeeController.php`
```php
public function create()
{
    $pageTitle = 'Create Employee';

    // RAW SQL Query awal
    $positions = DB::select('select * from positions');

    return view('employee.create', compact('pageTitle', 'positions'));
}
```

#### 2. Dropdown Position di `resources/views/employee/create.blade.php`
```html
<div class="col-md-12 mb-3">
    <label for="position" class="form-label">Position</label>
    <select name="position" id="position" class="form-select">
        @foreach ($positions as $position)
            <option value="{{ $position->id }}" {{ old('position') == $position->id ? 'selected' : '' }}>
                {{ $position->code.' - '.$position->name }}
            </option>
        @endforeach
    </select>
    @error('position')
        <div class="text-danger"><small>{{ $message }}</small></div>
    @enderror
</div>
```

#### 3. Method `store()` dengan Validasi Lengkap Termasuk Aturan `unique`
```php
public function store(Request $request)
{
    $messages = [
        'required' => ':Attribute harus diisi.',
        'email' => 'Isi :attribute dengan format yang benar',
        'numeric' => 'Isi :attribute dengan angka',
        'unique' => ':Attribute sudah terdaftar.'
    ];

    $validator = Validator::make($request->all(), [
        'firstName' => 'required',
        'lastName' => 'required',
        'email' => 'required|email|unique:employees,email',
        'age' => 'required|numeric',
        'position' => 'required',
    ], $messages);

    if ($validator->fails()) {
        return redirect()->back()->withErrors($validator)->withInput();
    }

    // INSERT QUERY
    DB::table('employees')->insert([
        'firstname' => $request->firstName,
        'lastname' => $request->lastName,
        'email' => $request->email,
        'age' => $request->age,
        'position_id' => $request->position,
        'created_at' => now(),
        'updated_at' => now(),
    ]);

    return redirect()->route('employees.index');
}
```

### 7.2 Jawaban Pertanyaan 7.5

#### 1. Jelaskan dan dokumentasikan setiap kode program yang Anda kerjakan pada bab ini.
* Menampilkan daftar posisi yang diambil dari database ke formulir tambah karyawan dalam bentuk dropdown `<select>`.
* Mengimplementasikan validasi input dengan aturan `required`, `numeric`, `email`, dan `unique:employees,email`.
* Jika validasi lolos, query builder `DB::table('employees')->insert([...])` mengeksekusi penambahan record baru ke database.

#### 2. Tambahkan aturan unique:employees,email pada field email beserta pesan error-nya. Tunjukkan hasilnya ketika email yang sama disimpan dua kali.
* Telah ditambahkan aturan:
  ```php
  'email' => 'required|email|unique:employees,email'
  ```
  dengan kustomisasi pesan error:
  ```php
  'unique' => ':Attribute sudah terdaftar.'
  ```
* **Hasil Uji Coba Input Ganda:**
  Ketika email `purnama.anaking@gmail.com` diinput kembali pada form create:
  * Aplikasi tidak crash / tidak memunculkan error fatal SQL `Integrity constraint violation (1062 Duplicate entry)`.
  * Form secara anggun menampilkan pesan error:
    `Email sudah terdaftar.` tepat di bawah kolom input email dengan border merah (is-invalid).

#### 3. Mengapa method store() diakhiri dengan redirect()->route('employees.index'), bukan view()?
* Praktik ini menerapkan pola **Post/Redirect/Get (PRG)**:
  1. Jika menggunakan `view()`, halaman hasil render tetap berada pada URL request POST.
  2. Saat pengguna me-refresh halaman (menekan F5), browser akan mencoba mengirimkan ulang paket data formulir POST (*Form Resubmission*), yang menyebabkan data ganda atau error validasi.
  3. Dengan `redirect()`, browser menerima instruksi HTTP status 302 untuk melakukan request HTTP `GET` baru ke rute `/employees`, sehingga riwayat navigasi bersih dan refresh halaman aman.

---

## Bab 8: Menampilkan Detail Data

### 8.1 Langkah Pengerjaan & Kode Program

#### 1. Method `show()` di `EmployeeController.php` (Raw SQL Awal)
```php
public function show(string $id)
{
    $pageTitle = 'Employee Detail';

    // RAW SQL QUERY
    $employee = collect(DB::select('
        select *, employees.id as employee_id, positions.name as position_name
        from employees
        left join positions on employees.position_id = positions.id
        where employees.id = ?
    ', [$id]))->first();

    return view('employee.show', compact('pageTitle', 'employee'));
}
```

#### 2. View `resources/views/employee/show.blade.php`
File `show.blade.php` menampilkan ringkasan data First Name, Last Name, Email, Age, dan Posisi karyawan bersangkutan secara read-only beserta tombol navigasi kembali ke halaman utama `/employees`.

### 8.2 Jawaban Pertanyaan 8.4

#### 1. Jelaskan dan dokumentasikan setiap kode program yang Anda kerjakan pada bab ini.
* Method `show()` menerima parameter `string $id` dari segmen URL `/employees/{id}`.
* Query SQL menggunakan placeholder parameter binding `?` yang dipasangkan dengan array `[$id]`.
* Fungsi `collect(...)->first()` digunakan untuk mengambil satu objek baris pertama dari array hasil `DB::select()`.

#### 2. Apa risikonya jika $id digabung langsung ke teks SQL, misalnya "... where employees.id = " . $id?
* Penggabungan (*string concatenation*) langsung nilai input ke dalam perintah SQL membuka celah kerentanan berbahaya berupa **SQL Injection (SQLi)**.
* Penyerang dapat memanipulasi parameter URL (contoh: `/employees/1 OR 1=1` atau menyisipkan subquery berbahaya) untuk membaca seluruh data rahasia, merusak struktur database, hingga melakukan penghapusan data sepihak. Penggunaan parameter binding `?` menjamin bahwa parameter diperlakukan murni sebagai data literal dan bukan bagian dari sintaks SQL yang dapat dieksekusi.

---

## Bab 9: Menghapus Data

### 9.1 Langkah Pengerjaan & Kode Program

#### 1. Method `destroy()` di `EmployeeController.php`
```php
public function destroy(string $id)
{
    // QUERY BUILDER
    DB::table('employees')
        ->where('id', $id)
        ->delete();

    return redirect()->route('employees.index');
}
```

### 9.2 Jawaban Pertanyaan 9.2

#### 1. Jelaskan dan dokumentasikan setiap kode program yang Anda kerjakan pada bab ini.
* Tombol delete pada view index dibungkus di dalam form dengan `@method('delete')` dan `@csrf`.
* Saat diklik, request HTTP DELETE dikirim ke route `employees.destroy`.
* Method `destroy()` menjalankan `DB::table('employees')->where('id', $id)->delete();` untuk menghapus record dengan ID terkait secara presisi dari database.

#### 2. Apa yang terjadi jika baris ->where('id', $id) dihapus dari method destroy()? Jawab tanpa mencobanya.
* Jika baris `->where('id', $id)` dihapus, maka perintah yang dijalankan menjadi:
  `DB::table('employees')->delete();`
* Perintah ini menghasilkan query SQL `DELETE FROM employees;` tanpa klausa filter `WHERE`. Akibatnya, **seluruh baris data pada tabel employees akan terhapus tanpa sisa** (tabel menjadi kosong).

---

## Bab 11: Tugas Praktikum & Implementasi Lengkap

Sesuai instruksi Bab 11 Subbab 11.1:
1. Menjawab seluruh pertanyaan Bab 3 s/d Bab 9 (Tuntas di atas).
2. Membuat fitur **Edit & Update** (`edit()`, `update()`, dan view `edit.blade.php`).
3. Mengubah seluruh Raw SQL query pada `index()`, `create()`, dan `show()` menjadi **Query Builder**.

### 9.1 Kode Akhir `app/Http/Controllers/EmployeeController.php`
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Validator;

class EmployeeController extends Controller
{
    /**
     * Display a listing of the resource.
     */
    public function index()
    {
        $pageTitle = 'Employee List';

        // QUERY BUILDER (Tugas 3)
        $employees = DB::table('employees')
            ->leftJoin('positions', 'employees.position_id', '=', 'positions.id')
            ->select('employees.*', 'employees.id as employee_id', 'positions.name as position_name')
            ->get();

        return view('employee.index', [
            'pageTitle' => $pageTitle,
            'employees' => $employees
        ]);
    }

    /**
     * Show the form for creating a new resource.
     */
    public function create()
    {
        $pageTitle = 'Create Employee';

        // QUERY BUILDER (Tugas 3)
        $positions = DB::table('positions')->get();

        return view('employee.create', compact('pageTitle', 'positions'));
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request)
    {
        $messages = [
            'required' => ':Attribute harus diisi.',
            'email' => 'Isi :attribute dengan format yang benar',
            'numeric' => 'Isi :attribute dengan angka',
            'unique' => ':Attribute sudah terdaftar.'
        ];

        $validator = Validator::make($request->all(), [
            'firstName' => 'required',
            'lastName' => 'required',
            'email' => 'required|email|unique:employees,email',
            'age' => 'required|numeric',
            'position' => 'required',
        ], $messages);

        if ($validator->fails()) {
            return redirect()->back()->withErrors($validator)->withInput();
        }

        // INSERT QUERY (QUERY BUILDER)
        DB::table('employees')->insert([
            'firstname' => $request->firstName,
            'lastname' => $request->lastName,
            'email' => $request->email,
            'age' => $request->age,
            'position_id' => $request->position,
            'created_at' => now(),
            'updated_at' => now(),
        ]);

        return redirect()->route('employees.index');
    }

    /**
     * Display the specified resource.
     */
    public function show(string $id)
    {
        $pageTitle = 'Employee Detail';

        // QUERY BUILDER (Tugas 3)
        $employee = DB::table('employees')
            ->leftJoin('positions', 'employees.position_id', '=', 'positions.id')
            ->select('employees.*', 'employees.id as employee_id', 'positions.name as position_name')
            ->where('employees.id', $id)
            ->first();

        return view('employee.show', compact('pageTitle', 'employee'));
    }

    /**
     * Show the form for editing the specified resource. (Tugas 2)
     */
    public function edit(string $id)
    {
        $pageTitle = 'Edit Employee';

        // QUERY BUILDER
        $positions = DB::table('positions')->get();
        $employee = DB::table('employees')
            ->where('id', $id)
            ->first();

        return view('employee.edit', compact('pageTitle', 'positions', 'employee'));
    }

    /**
     * Update the specified resource in storage. (Tugas 2)
     */
    public function update(Request $request, string $id)
    {
        $messages = [
            'required' => ':Attribute harus diisi.',
            'email' => 'Isi :attribute dengan format yang benar',
            'numeric' => 'Isi :attribute dengan angka',
            'unique' => ':Attribute sudah terdaftar.'
        ];

        // Validasi dengan mengabaikan ID saat ini untuk pengecekan unique email
        $validator = Validator::make($request->all(), [
            'firstName' => 'required',
            'lastName' => 'required',
            'email' => 'required|email|unique:employees,email,' . $id,
            'age' => 'required|numeric',
            'position' => 'required',
        ], $messages);

        if ($validator->fails()) {
            return redirect()->back()->withErrors($validator)->withInput();
        }

        // UPDATE QUERY (QUERY BUILDER)
        DB::table('employees')
            ->where('id', $id)
            ->update([
                'firstname' => $request->firstName,
                'lastname' => $request->lastName,
                'email' => $request->email,
                'age' => $request->age,
                'position_id' => $request->position,
                'updated_at' => now(),
            ]);

        return redirect()->route('employees.index');
    }

    /**
     * Remove the specified resource from storage.
     */
    public function destroy(string $id)
    {
        // DELETE QUERY (QUERY BUILDER)
        DB::table('employees')
            ->where('id', $id)
            ->delete();

        return redirect()->route('employees.index');
    }
}
```

### 9.2 Kode View `resources/views/employee/edit.blade.php` (Tugas 2)
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ $pageTitle }}</title>
    @vite('resources/sass/app.scss')
</head>
<body>
    <nav class="navbar navbar-expand-md navbar-dark bg-primary">
        <div class="container">
            <a href="{{ route('home') }}" class="navbar-brand mb-0 h1"><i class="bi-hexagon-fill me-2"></i> Data Master</a>

            <button type="button" class="navbar-toggler" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="navbarSupportedContent">
                <hr class="d-lg-none text-white-50">

                <ul class="navbar-nav flex-row flex-wrap">
                    <li class="nav-item col-2 col-md-auto"><a href="{{ route('home') }}" class="nav-link">Home</a></li>
                    <li class="nav-item col-2 col-md-auto"><a href="{{ route('employees.index') }}" class="nav-link active">Employee List</a></li>
                </ul>

                <hr class="d-lg-none text-white-50">

                <a href="{{ route('profile') }}" class="btn btn-outline-light my-2 ms-md-auto"><i class="bi-person-circle me-1"></i> My Profile</a>
            </div>
        </div>
    </nav>

    <div class="container-sm mt-5">
        <form action="{{ route('employees.update', ['employee' => $employee->id]) }}" method="POST">
            @csrf
            @method('put')
            <div class="row justify-content-center">
                <div class="p-5 bg-light rounded-3 border col-xl-6">

                    @if ($errors->any())
                        @foreach ($errors->all() as $error)
                            <div class="alert alert-danger alert-dismissible fade show">
                               {{ $error }}
                               <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
                            </div>
                        @endforeach
                    @endif

                    <div class="mb-3 text-center">
                        <i class="bi-person-circle fs-1"></i>
                        <h4>Edit Employee</h4>
                    </div>
                    <hr>
                    <div class="row">
                        <div class="col-md-6 mb-3">
                            <label for="firstName" class="form-label">First Name</label>
                            <input class="form-control @error('firstName') is-invalid @enderror" type="text" name="firstName" id="firstName" value="{{ old('firstName', $employee->firstname) }}" placeholder="Enter First Name">
                            @error('firstName')
                                <div class="text-danger"><small>{{ $message }}</small></div>
                            @enderror
                        </div>
                        <div class="col-md-6 mb-3">
                            <label for="lastName" class="form-label">Last Name</label>
                            <input class="form-control @error('lastName') is-invalid @enderror" type="text" name="lastName" id="lastName" value="{{ old('lastName', $employee->lastname) }}" placeholder="Enter Last Name">
                            @error('lastName')
                                <div class="text-danger"><small>{{ $message }}</small></div>
                            @enderror
                        </div>
                        <div class="col-md-6 mb-3">
                            <label for="email" class="form-label">Email</label>
                            <input class="form-control @error('email') is-invalid @enderror" type="text" name="email" id="email" value="{{ old('email', $employee->email) }}" placeholder="Enter Email">
                            @error('email')
                                <div class="text-danger"><small>{{ $message }}</small></div>
                            @enderror
                        </div>
                        <div class="col-md-6 mb-3">
                            <label for="age" class="form-label">Age</label>
                            <input class="form-control @error('age') is-invalid @enderror" type="text" name="age" id="age" value="{{ old('age', $employee->age) }}" placeholder="Enter Age">
                            @error('age')
                                <div class="text-danger"><small>{{ $message }}</small></div>
                            @enderror
                        </div>
                        <div class="col-md-12 mb-3">
                            <label for="position" class="form-label">Position</label>
                            <select name="position" id="position" class="form-select">
                                @php
                                    $selected = old('position', $employee->position_id);
                                @endphp
                                @foreach ($positions as $position)
                                    <option value="{{ $position->id }}" {{ $selected == $position->id ? 'selected' : '' }}>
                                        {{ $position->code.' - '.$position->name }}
                                    </option>
                                @endforeach
                            </select>
                            @error('position')
                                <div class="text-danger"><small>{{ $message }}</small></div>
                            @enderror
                        </div>
                    </div>
                    <hr>
                    <div class="row">
                        <div class="col-md-6 d-grid">
                            <a href="{{ route('employees.index') }}" class="btn btn-outline-dark btn-lg mt-3"><i class="bi-arrow-left-circle me-2"></i> Cancel</a>
                        </div>
                        <div class="col-md-6 d-grid">
                            <button type="submit" class="btn btn-dark btn-lg mt-3"><i class="bi-check-circle me-2"></i> Edit</button>
                        </div>
                    </div>
                </div>
            </div>
        </form>
    </div>

    @vite('resources/js/app.js')
</body>
</html>
```

---

## 10. Daftar Periksa Sebelum Mengumpulkan

* [x] **`php artisan migrate:fresh --seed` berjalan tanpa error.**
  * Migration membuat 5 tabel termasuk positions dan employees.
  * Seeder mengisi 3 data posisi (FE, BE, SA) dan 3 karyawan (Purnama, Adzanil, Berlian).
* [x] **Halaman `/employees`, `/employees/create`, dan `/employees/{id}` dapat dibuka tanpa error.**
* [x] **Tambah, edit, dan hapus karyawan tersimpan ke database (cek di MySQL/phpMyAdmin).**
* [x] **Tidak ada lagi `DB::select()` di `EmployeeController` (Tugas 3 selesai menggunakan Query Builder murni).**
* [x] **Jawaban semua soal Pertanyaan Bab 3 sampai Bab 9 lengkap dan terdokumentasi.**
* [x] **Project telah di-commit ke Git di branch `main` siap di-push ke GitHub.**
