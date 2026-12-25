# Portofolio ASN — Gunawan Karmoredjo

Portofolio ASN digital berbasis **React JS + Vite**, responsif untuk ponsel dan desktop.

**Live:** https://gkar0208.github.io/portofolio-asn/

## Menjalankan

```bash
npm install
npm run dev
```

Buka alamat lokal yang ditampilkan Vite.

## Build produksi

```bash
npm run build
npm run preview
```

Hasil build berada di folder `dist/`.

## Mengubah data

Semua data utama berada di:

```text
src/data/profile.js
```

Isi `photo` dengan alamat/path foto resmi dan `email` bila ingin ditampilkan. Jangan memasukkan NIP lengkap, data pegawai, atau dokumen internal ke portofolio publik.

## Fitur

- Hero profil ASN dan kartu identitas digital
- Prinsip kerja dan nilai BerAKHLAK
- Keahlian administrasi kepegawaian dan digital
- Timeline peran dan tanggung jawab
- Filter proyek berdasarkan kategori
- Tautan YouTube dan GitHub
- Salin ringkasan profil
- Cetak / simpan PDF
- Tampilan responsif dan animasi ringan
