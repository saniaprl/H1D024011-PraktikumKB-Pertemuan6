# Studi Kasus Backpropagation (XOR)

**Nama:** Sani Aprillia Anjani 
**NIM:** H1D024011 
**SHIFT AWAL:** H
**SHIFT AKHIR:** E

## Deskripsi
Project ini merupakan implementasi algoritma **Backpropagation** untuk menyelesaikan masalah **XOR** menggunakan Python.

Backpropagation adalah metode pembelajaran pada Jaringan Syaraf Tiruan (JST) yang digunakan untuk memperbaiki bobot berdasarkan error yang dihasilkan.

## Struktur File
- `Backpropagation.py` → berisi implementasi algoritma Backpropagation
- `Backpropagation_xor.py` → program utama untuk menjalankan model
- `hasilBackpropagation.txt` → output hasil pelatihan model

## Cara Menjalankan Program
1. Pastikan sudah menginstall library:
  ```bash
  pip install numpy matplotlib
  ```
2. Jalankan Program
  ```bash
  python Backpropagation_xor.py
  ```

## Hasil
Program akan menghasilkan:
- File `hasilBackpropagation.txt` yang berisi:
- proses forward & backward propagation
- perubahan bobot dan bias
- nilai error tiap epoch
- Grafik penurunan error (SSE)


