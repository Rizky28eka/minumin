<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Minumin: aplikasi toko minuman dengan keranjang

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Provider](https://img.shields.io/badge/Provider-5C6BC0?style=flat-square)](#tech-stack)

Minumin adalah toko minuman kecil. Pelanggan melihat menu, menambah minuman ke keranjang yang diselaraskan oleh Provider, dan berpindah antara toko dan keranjang lewat navigasi bawah.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dan manajemen state, bukan toko sungguhan.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |   |   |
|---|---|---|
| <img src="https://i.postimg.cc/02JZrfRt/Jepretan-Layar-2023-06-11-pukul-13-13-56.png" alt="Minumin 1" width="200" /> | <img src="https://i.postimg.cc/4xkPc9XX/Jepretan-Layar-2023-06-11-pukul-13-14-03.png" alt="Minumin 2" width="200" /> | <img src="https://i.postimg.cc/8zRHmzCM/Jepretan-Layar-2023-06-11-pukul-13-14-06.png" alt="Minumin 3" width="200" /> |

## Latar belakang

Keranjang adalah state bersama paling sederhana di aplikasi toko, sehingga cocok sebagai latihan pertama Provider. Proyek ini menyimpan keranjang di satu model dan halaman toko serta keranjang membacanya.

## Fitur

**Toko**
- Halaman toko dengan menu minuman.
- Tambah ke keranjang dengan pesan konfirmasi.

**Keranjang**
- Halaman keranjang untuk melihat dan menghapus item.
- Navigasi bawah gaya Google antara toko dan keranjang.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=2.19.3 <3.0.0`) |
| Manajemen state | Provider |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.7 (Dart SDK `>=2.19.3 <3.0.0`). Flutter 3.10 ke atas memakai Dart 3, jadi naikkan batas SDK di `pubspec.yaml` dulu bila memakai Flutter terbaru.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/minumin.git
cd minumin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
