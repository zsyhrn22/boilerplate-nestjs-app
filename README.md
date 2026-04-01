# Boilerplate NestJS App

Boilerplate ini adalah fondasi backend berbasis NestJS untuk mempercepat pembuatan REST API yang rapi, konsisten, dan siap dikembangkan. Struktur dasarnya sudah menyiapkan konfigurasi environment, koneksi database, cache Redis, integrasi Supabase, validasi request, error handling global, serta setup Docker untuk `development`, `staging`, dan `production`.

Tujuan boilerplate ini adalah supaya Anda tidak mulai dari nol setiap kali membuat project backend. Anda bisa langsung fokus ke fitur bisnis, sementara kebutuhan dasar aplikasi sudah tersedia dan terorganisir.

## Teknologi yang Digunakan

Project ini dibangun dengan stack berikut:

- `NestJS 11` sebagai framework backend utama.
- `TypeScript` untuk penulisan kode yang lebih aman dan terstruktur.
- `TypeORM` untuk integrasi ORM ke database.
- `PostgreSQL` sebagai database utama.
- `Redis` untuk caching.
- `Supabase JS Client` untuk kebutuhan integrasi Supabase.
- `class-validator` dan `class-transformer` untuk validasi dan transformasi request.
- `Docker` dan `Docker Compose` untuk menjalankan aplikasi per environment.
- `Jest` untuk unit test dan e2e test.
- `ESLint` dan `Prettier` untuk menjaga kualitas dan konsistensi kode.

## Fitur yang Sudah Disiapkan

Beberapa hal penting yang sudah tersedia di boilerplate ini:

- Konfigurasi environment terpusat melalui folder `environments/`.
- Prefix global API di `/api`.
- Endpoint health check di `/api/health`.
- Global validation pipe untuk memvalidasi input request.
- Global error filter untuk menyamakan format error response.
- Koneksi PostgreSQL dengan `autoLoadEntities`.
- Cache manager berbasis Redis.
- Docker Compose terpisah untuk `development`, `staging`, dan `production`.
- Dockerfile multi-stage untuk build development dan production.

## Struktur Singkat Project

```text
.
|-- docker/
|-- environments/
|-- src/
`-- test/
```

Penjelasan folder utamanya:

- `src/` berisi source code aplikasi NestJS.
- `test/` berisi pengujian e2e.
- `docker/` berisi `Dockerfile` dan file `docker-compose` untuk tiap environment.
- `environments/` berisi file environment aplikasi.

## Cara Kerja Konfigurasi Environment

Aplikasi membaca file environment berdasarkan nilai `NODE_ENV`.

Urutan file yang dicari saat `NODE_ENV` diisi:

- `environments/.env.{NODE_ENV}.local`
- `environments/.env.{NODE_ENV}`
- `environments/.env.local`
- `environments/.env`

Contoh:

- Jika `NODE_ENV=development`, maka aplikasi akan mencoba membaca `environments/.env.development.local` lalu `environments/.env.development`.

Ini berguna agar konfigurasi per environment tetap rapi dan mudah dipisahkan.

## Variabel Environment yang Perlu Diisi

Gunakan file contoh berikut sebagai dasar:

```bash
environments/.env.example
```

Lalu buat file environment sesuai kebutuhan. Contoh untuk development:

```powershell
Copy-Item environments/.env.example environments/.env.development
```

Jika perlu staging dan production, buat juga:

```powershell
Copy-Item environments/.env.example environments/.env.staging
Copy-Item environments/.env.example environments/.env.production
```

Variabel penting yang perlu diisi:

- `NODE_ENV`
- `APP_HOST`
- `APP_PORT`
- `APP_PUBLISHED_PORT`
- `DB_HOST`
- `DB_PORT`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`
- `POSTGRES_PUBLISHED_PORT`
- `REDIS_PASSWORD`
- `REDIS_PORT`
- `REDIS_PUBLISHED_PORT`
- `CACHE_URL`
- `SUPABASE_URL`
- `SUPABASE_KEY`

## Cara Menjalankan Project

### 1. Menjalankan Tanpa Docker

Cara ini cocok jika PostgreSQL dan Redis sudah tersedia di mesin lokal atau di server lain.

1. Install dependency:

```bash
npm install
```

2. Buat file environment:

```powershell
Copy-Item environments/.env.example environments/.env.development
```

3. Isi value pada `environments/.env.development`.

4. Set environment:

```powershell
$env:NODE_ENV="development"
```

5. Jalankan aplikasi:

```bash
npm run start:dev
```

Secara default, aplikasi akan berjalan sesuai nilai `APP_HOST` dan `APP_PORT`.

### 2. Menjalankan Dengan Docker Untuk Development

Cara ini paling praktis untuk development karena aplikasi, PostgreSQL, dan Redis dijalankan bersama lewat Docker Compose.

1. Buat file environment development:

```powershell
Copy-Item environments/.env.example environments/.env.development
```

2. Isi semua value yang dibutuhkan di file tersebut.

3. Jalankan container:

```bash
npm run docker:dev
```

Command ini akan:

- Menjalankan aplikasi NestJS dalam mode development.
- Menyalakan PostgreSQL dan Redis.
- Melakukan sinkronisasi file source untuk proses development.
- Menjalankan reload otomatis saat ada perubahan kode.

### 3. Menjalankan Dengan Docker Untuk Staging

1. Buat file staging:

```powershell
Copy-Item environments/.env.example environments/.env.staging
```

2. Isi konfigurasi staging.

3. Jalankan:

```bash
npm run docker:staging
```

Mode ini menjalankan container di background dan memakai target production pada Dockerfile.

### 4. Menjalankan Dengan Docker Untuk Production

1. Buat file production:

```powershell
Copy-Item environments/.env.example environments/.env.production
```

2. Isi konfigurasi production.

3. Jalankan:

```bash
npm run docker:prod
```

Mode ini ditujukan untuk deployment dengan build yang lebih ringan karena dependency development tidak ikut dipasang pada image final.

## Endpoint Dasar

Setelah aplikasi berjalan, Anda bisa cek endpoint berikut:

```text
GET /api/health
```

Response-nya akan mengembalikan status aplikasi dan timestamp.

## Script Penting

Beberapa script yang sering dipakai:

- `npm run start:dev` menjalankan aplikasi dalam mode development.
- `npm run build` build project ke folder `dist`.
- `npm run start:prod` menjalankan hasil build production.
- `npm run lint` menjalankan lint dan perbaikan otomatis.
- `npm run test` menjalankan unit test.
- `npm run test:e2e` menjalankan e2e test.
- `npm run docker:dev` menjalankan environment development dengan Docker.
- `npm run docker:staging` menjalankan environment staging dengan Docker.
- `npm run docker:prod` menjalankan environment production dengan Docker.

## Catatan Penting

- `synchronize` TypeORM aktif saat `NODE_ENV=development`. Jangan mengandalkan ini untuk staging atau production.
- Untuk staging dan production, lebih aman gunakan migration untuk perubahan schema database.
- File rahasia sebaiknya tidak di-commit. Simpan hanya file contoh seperti `.env.example`.
