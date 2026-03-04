# Proyek Klasifikasi Gambar – Garbage Classification

## Deskripsi Proyek
Proyek ini merupakan implementasi model Deep Learning untuk mengklasifikasikan gambar sampah ke dalam 6 kategori, yaitu:

- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

Model dibangun menggunakan TensorFlow dan memanfaatkan Transfer Learning untuk meningkatkan performa klasifikasi.

---

## Dataset
Dataset yang digunakan adalah dataset Garbage Classification dengan 6 kelas gambar sampah.

Struktur kelas:
- cardboard
- glass
- metal
- paper
- plastic
- trash

---

## Hasil Training

- Training Accuracy: > 89%
- Validation Accuracy: > 85%

Model telah memenuhi kriteria minimal akurasi 85% sesuai ketentuan submission.

---

## Format Model yang Disimpan

Model disimpan dalam 3 format:

1. SavedModel (`saved_model/`)
2. TensorFlow Lite (`tflite/model.tflite`)
3. TensorFlow.js (`tfjs_model/`)

---
