---
layout: post
title: "Studi Kasus: Logika Kontrol Level Dua Tangki Berbasis DCS"
date: 2026-12-16
---

Dalam proses industri, pengendalian ketinggian (*level control*) cairan pada tangki berjenjang merupakan salah satu aplikasi fundamental dalam **Sistem Kendali**. Proyek ini mensimulasikan pengaturan aliran air pada dua tangki menggunakan arsitektur **Distributed Control System (DCS)**.

### Cara Kerja Sistem
1. **Pembacaan Sensor Level:** Sensor mendeteksi batas ketinggian air minimum (*Low Level*) dan maksimum (*High Level*) pada Tangki 1 dan Tangki 2.
2. **Logika Pengendalian:** Controller pada DCS memproses sinyal masukan untuk menentukan kondisi buka-tutup katup (*control valve*) dan status operasi pompa pengisi.
3. **Proteksi & Kestabilan:** Sistem otomatis menghentikan pompa ketika batas maksimum tercapai untuk mencegah *overflow*, serta membuka aliran ke tangki berikutnya sesuai kebutuhan proses.

### Pembelajaran Teknis
Melalui proyek ini, diterapkan konsep dasar *interlock*, pemetaan sinyal input/output industri, serta perancangan *Human-Machine Interface* (HMI) sederhana untuk memantau status pompa dan level tangki secara *real-time*.
