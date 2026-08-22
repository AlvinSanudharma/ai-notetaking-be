# Penjelasan Kode: `example_repository.go`

> [!NOTE]
> File ini merupakan **Repository Layer** dalam arsitektur aplikasi. Repository bertanggung jawab untuk berkomunikasi langsung dengan database. Semua operasi baca/tulis ke database dilakukan di layer ini.

**Lokasi file:** [example_repository.go](file:///Users/iputualvinsanudharma/Documents/Labs%20Website/GOLANG/ai-notetaking-be/internal/repository/example_repository.go)

---

## Diagram Arsitektur

```mermaid
graph TD
    A["Handler / Controller"] --> B["Service Layer"]
    B --> C["Repository Layer (file ini)"]
    C --> D["Database PostgreSQL"]
    C -.-> E["entity.Example (struct data)"]
    C -.-> F["database.DatabaseQueryer (interface query)"]
```

---

## Penjelasan Baris per Baris

### Baris 1 — Deklarasi Package

```go
package repository
```

Baris ini mendeklarasikan bahwa file ini milik package bernama `repository`. Semua file Go di dalam folder yang sama harus memiliki nama package yang sama. Package `repository` mengelompokkan semua kode yang berhubungan dengan akses database.

---

### Baris 3–9 — Import Package

```go
import (
    "ai-notetaking-be/internal/entity"
    "ai-notetaking-be/pkg/database"
    "context"

    "github.com/jackc/pgx/v5/pgxpool"
)
```

| Package | Penjelasan |
|---|---|
| `ai-notetaking-be/internal/entity` | Package internal yang berisi struct/model data. Di sini dipakai untuk `entity.Example` yang memiliki field `Message string`. |
| `ai-notetaking-be/pkg/database` | Package internal yang berisi interface `DatabaseQueryer` — sebuah abstraksi untuk menjalankan query ke database (mendukung `Exec`, `Query`, dan `QueryRow`). |
| `context` | Package bawaan Go untuk mengelola **context** (batas waktu, pembatalan request, dan passing data antar fungsi). |
| `github.com/jackc/pgx/v5/pgxpool` | Library pihak ketiga untuk koneksi **PostgreSQL** menggunakan **connection pool**. `pgxpool.Pool` mengelola banyak koneksi database secara efisien. |

---

### Baris 11–14 — Interface `IExampleRepository`

```go
type IExampleRepository interface {
    UsingTx(ctx context.Context, tx database.DatabaseQueryer) IExampleRepository
    Ping(ctx context.Context) (*entity.Example, error)
}
```

Ini adalah **interface** — sebuah kontrak yang mendefinisikan **method apa saja** yang harus dimiliki oleh sebuah repository contoh.

| Method | Penjelasan |
|---|---|
| `UsingTx(ctx, tx) IExampleRepository` | Membuat salinan repository baru yang menggunakan **transaksi database** (`tx`) sebagai pengganti koneksi biasa. Berguna ketika kita ingin menjalankan beberapa query dalam satu transaksi (semua berhasil atau semua dibatalkan). Mengembalikan interface yang sama sehingga bisa dipakai secara **fluent** (berantai). |
| `Ping(ctx) (*entity.Example, error)` | Menjalankan query sederhana ke database untuk mengecek apakah koneksi berfungsi. Mengembalikan pointer ke `entity.Example` dan error (jika ada). |

> [!TIP]
> Menggunakan interface memungkinkan kita membuat **mock** saat testing. Kita bisa mengganti implementasi asli dengan implementasi palsu tanpa mengubah kode yang memanggilnya.

---

### Baris 16–18 — Struct `exampleRepository`

```go
type exampleRepository struct {
    db database.DatabaseQueryer
}
```

Ini adalah **struct** (implementasi konkret) dari interface `IExampleRepository`.

- Nama struct menggunakan huruf kecil (`exampleRepository`) → artinya **tidak dapat diakses dari luar package** (unexported/private). Hanya bisa dibuat melalui fungsi `NewExampleRepository`.
- Field `db` bertipe `database.DatabaseQueryer` — ini adalah koneksi database yang akan digunakan untuk menjalankan query. Karena bertipe interface, field ini bisa diisi dengan `pgxpool.Pool` (koneksi biasa) maupun transaction object.

---

### Baris 20–24 — Method `UsingTx`

```go
func (n *exampleRepository) UsingTx(ctx context.Context, tx database.DatabaseQueryer) IExampleRepository {
    return &exampleRepository{
        db: tx,
    }
}
```

**Langkah demi langkah:**

1. `func (n *exampleRepository)` → Method ini milik struct `exampleRepository`. Variable `n` adalah **receiver** (referensi ke instance struct saat ini).
2. Parameter `ctx context.Context` → Context untuk mengontrol batas waktu dan pembatalan. (Dalam implementasi ini belum digunakan, tapi disediakan untuk konsistensi.)
3. Parameter `tx database.DatabaseQueryer` → Objek transaksi database yang akan menggantikan koneksi biasa.
4. `return &exampleRepository{db: tx}` → Membuat **instance baru** dari `exampleRepository` dengan `db` diisi oleh `tx` (transaksi), lalu mengembalikan **pointer**-nya.

> [!IMPORTANT]
> Method ini **tidak mengubah** instance yang sudah ada. Ia membuat instance **baru** dengan koneksi yang berbeda. Ini mengikuti prinsip **immutability** — instance asli tetap aman digunakan di tempat lain.

---

### Baris 26–40 — Method `Ping`

```go
func (n *exampleRepository) Ping(ctx context.Context) (*entity.Example, error) {
    row := n.db.QueryRow(
        ctx,
        `SELECT 'hello' AS "message"`,
    )
    var example entity.Example
    err := row.Scan(
        &example.Message,
    )
    if err != nil {
        return nil, err
    }

    return &example, nil
}
```

**Langkah demi langkah:**

| Baris | Kode | Penjelasan |
|---|---|---|
| 27–30 | `row := n.db.QueryRow(ctx, ...)` | Menjalankan query SQL yang mengembalikan **satu baris** hasil. Query-nya adalah `SELECT 'hello' AS "message"` — ini hanya mengambil string `"hello"` dan memberi alias kolom `"message"`. Ini berfungsi sebagai **health check** (pengecekan apakah database bisa diakses). |
| 31 | `var example entity.Example` | Mendeklarasikan variabel `example` bertipe `entity.Example` (struct dengan field `Message string`). Variabel ini akan diisi dengan data dari hasil query. |
| 32–34 | `err := row.Scan(&example.Message)` | `Scan` membaca kolom dari hasil query dan **menyimpannya** ke field `example.Message`. Tanda `&` berarti kita memberikan **alamat memori** (pointer) supaya `Scan` bisa mengisi nilainya secara langsung. |
| 35–37 | `if err != nil { return nil, err }` | **Error handling**: Jika terjadi error saat membaca data (misalnya database tidak tersedia atau tipe data tidak cocok), fungsi langsung mengembalikan `nil` (tanpa data) dan error-nya. |
| 39 | `return &example, nil` | Jika semua berjalan lancar, mengembalikan **pointer** ke struct `example` (yang berisi `Message: "hello"`) dan `nil` untuk error (artinya tidak ada error). |

---

### Baris 42–46 — Fungsi `NewExampleRepository` (Constructor)

```go
func NewExampleRepository(db *pgxpool.Pool) IExampleRepository {
    return &exampleRepository{
        db: db,
    }
}
```

Ini adalah **constructor function** — fungsi untuk membuat instance baru dari `exampleRepository`.

| Aspek | Penjelasan |
|---|---|
| Parameter `db *pgxpool.Pool` | Menerima connection pool PostgreSQL. `pgxpool.Pool` mengimplementasikan interface `DatabaseQueryer`, sehingga bisa dimasukkan ke field `db`. |
| Return type `IExampleRepository` | Mengembalikan **interface**, bukan struct konkret. Ini memastikan bahwa kode yang menggunakan repository hanya bergantung pada interface, bukan implementasi spesifik. |
| `return &exampleRepository{db: db}` | Membuat instance baru dengan field `db` diisi oleh connection pool, lalu mengembalikan pointer-nya. |

> [!TIP]
> Pattern ini disebut **Dependency Injection**. Koneksi database tidak dibuat di dalam repository, tapi **diberikan dari luar**. Ini membuat kode lebih mudah di-test dan lebih fleksibel.

---

## Ringkasan Alur Kerja

```mermaid
sequenceDiagram
    participant App as Main Application
    participant Repo as exampleRepository
    participant DB as PostgreSQL

    App->>Repo: NewExampleRepository(pool)
    Note over Repo: Instance dibuat dengan connection pool

    App->>Repo: Ping(ctx)
    Repo->>DB: SELECT 'hello' AS "message"
    DB-->>Repo: Row hasil query
    Repo->>Repo: row.Scan(&example.Message)
    Repo-->>App: &example ("hello"), nil
```

## Konsep-Konsep Penting

| Konsep | Penjelasan Singkat |
|---|---|
| **Interface** | Kontrak yang mendefinisikan method. Memungkinkan polimorfisme dan mocking saat testing. |
| **Struct (unexported)** | Implementasi private yang hanya bisa diakses melalui constructor. Menyembunyikan detail internal. |
| **Constructor Function** | Fungsi `NewXxx()` yang membuat dan mengembalikan instance. Pattern standar di Go. |
| **Dependency Injection** | Koneksi database diberikan dari luar, bukan dibuat di dalam repository. |
| **Transaction Support** | Method `UsingTx` memungkinkan penggunaan transaksi tanpa mengubah logika query. |
| **Error Handling** | Setiap operasi yang bisa gagal dicek error-nya dan dikembalikan ke pemanggil. |
| **Context** | Digunakan untuk mengelola batas waktu dan pembatalan operasi database. |
