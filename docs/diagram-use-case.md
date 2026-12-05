
# Diagram Use Case Sistem KantinKita

## 1. Aktor Sistem
- Mahasiswa
- Kasir
- Pemilik Stan
- Pengelola Kantin

## 2. Diagram Use Case

```mermaid
flowchart TB
    M[Mahasiswa]
    K[Kasir]
    P[Pemilik Stan]
    G[Pengelola Kantin]

    subgraph Sistem_KantinKita [Sistem KantinKita]
        U1((Login))
        U2((Melihat Daftar Menu))
        U3((Mencari Menu))
        U4((Membuat Preorder))
        U5((Memilih Waktu Pengambilan))
        U6((Melihat Status Pesanan))
        U7((Melihat Riwayat Pesanan))
        U8((Mencatat Transaksi))
        U9((Mengelola Status Pesanan))
        U10((Membatalkan Pesanan))
        U11((Memperbarui Stok))
        U12((Mengelola Ketersediaan Menu))
        U13((Melihat Laporan Penjualan))
        U14((Menyaring Laporan))
    end

    M --> U1
    M --> U2
    M --> U3
    M --> U4
    M --> U5
    M --> U6
    M --> U7

    K --> U1
    K --> U8
    K --> U9
    K --> U10

    P --> U1
    P --> U11
    P --> U12

    G --> U1
    G --> U13
    G --> U14
```

## 3. Penjelasan Diagram
Diagram menunjukkan hubungan antara empat aktor dengan fitur yang tersedia pada sistem KantinKita.

- Mahasiswa menggunakan fitur pemesanan makanan.
- Kasir mengelola transaksi dan status pesanan.
- Pemilik stan mengelola stok dan ketersediaan menu.
- Pengelola kantin memantau laporan penjualan.

## 4. Kesimpulan
Diagram Use Case digunakan untuk menggambarkan interaksi aktor dengan sistem KantinKita sebagai acuan dalam proses pengembangan perangkat lunak.
