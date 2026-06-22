
# Praktikum 14  Keamanan API, Token Auth, dan Axios Interceptors
## NAMA: Albhani Fadillah Haryady
## NIM: 312410130






### Tujuan
1. Memahami Token-Based Authentication pada RESTful API.
2. Mengimplementasikan Filters CI4 untuk mengamankan endpoint API.
3. Memahami dan mengimplementasikan Axios Interceptors pada VueJS.
4. Pengujian transmisi data aman antara Frontend SPA dan Backend API.

### Teori Singkat
Praktikum sebelumnya hanya mengamankan di sisi klien (client-side security). Endpoint API masih bisa ditembak langsung via Postman tanpa autentikasi. Oleh karena itu perlu **Server-Side Security** menggunakan token yang dikirim di HTTP Header setiap request.

**Axios Interceptors** secara otomatis menyuntikkan token ke setiap request keluar tanpa perlu menulis ulang kode di setiap fungsi.

### Langkah-langkah

#### TAHAP 1: Backend CI4 — API Auth Filter

**1.1 Membuat Filter `app/Filters/ApiAuthFilter.php`**

Filter memeriksa keberadaan token pada header `Authorization: Bearer <token>` setiap request masuk.

```php
public function before(RequestInterface $request, $arguments = null)
{
    $authHeader = $request->getServer('HTTP_AUTHORIZATION');
    if (!$authHeader) {
        return Services::response()->setStatusCode(401)->setJSON([
            'status' => 401, 'messages' => 'Akses Ditolak. Token tidak ditemukan!'
        ]);
    }
    // validasi token...
}
```

**1.2 Mendaftarkan Filter di `app/Config/Filters.php`**

```php
'apiauth' => \App\Filters\ApiAuthFilter::class,
```

**1.3 Menerapkan Filter ke Route POST, PUT, DELETE**

```php
$routes->post('post', 'Api\Post::create', ['filter' => 'apiauth']);
$routes->put('post/(:segment)', 'Api\Post::update/$1', ['filter' => 'apiauth']);
$routes->delete('post/(:segment)', 'Api\Post::delete/$1', ['filter' => 'apiauth']);
```

#### TAHAP 2: Frontend VueJS — Axios Interceptors

Menambahkan konfigurasi interceptor di `app.js` untuk otomatis menyuntikkan token ke setiap request:

```javascript
axios.interceptors.request.use((config) => {
    const token = localStorage.getItem('userToken');
    if (token) {
        config.headers['Authorization'] = 'Bearer ' + token;
    }
    return config;
});

// Tangkap response 401 secara global
axios.interceptors.response.use(
    (response) => response,
    (error) => {
        if (error.response && error.response.status === 401) {
            alert('Sesi Anda telah berakhir. Silakan login kembali.');
            localStorage.clear();
            window.location.href = '#/login';
        }
        return Promise.reject(error);
    }
);
```

### Pengujian

**Skenario 1 — Tanpa Token (via Postman):**
- Tembak `POST http://localhost/labci4/public/post` tanpa header Authorization
- Response: `401 Unauthorized`
![1](gambar/1.png)

**Skenario 2 — Dengan Token (via browser setelah login):**
- Login, lalu tambah/ubah/hapus artikel
- Axios Interceptor otomatis menyertakan token di background
- Operasi berhasil
![1](gambar/2.png)
![1](gambar/3.png)



## Teknologi yang Digunakan

- **Backend:** PHP 8, CodeIgniter 4
- **Frontend:** VueJS 3, Vue Router 4, Axios
- **Database:** MySQL
- **Tools:** XAMPP, VSCode, Postman, Git

---

## Cara Menjalankan

### Backend (CI4)
```bash
cd htdocs/lab7_php_ci/ci4
php spark serve
```
Akses: `http://localhost:8080`

### Frontend (VueJS)
Buka langsung di browser:
```
http://localhost/lab8_vuejs/index.html
```
