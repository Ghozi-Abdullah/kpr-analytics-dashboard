# KPR Analytics Dashboard (Demo)

Dashboard pemantauan KPR harian: outstanding, NPL, SML, disburse terhadap target, realisasi per sumber, segmen portofolio, dan SLA berkas pengajuan, lengkap dengan peta wilayah Indonesia dan asisten tanya data.

**Semua angka, nama cabang, dan kode di demo ini adalah data dummy.** Tidak ada data milik perusahaan mana pun.

[**Buka demo →**](https://ghozi-abdullah.github.io/kpr-analytics-dashboard/)

## Halaman

| Halaman | Isi |
|---|---|
| **Direktur** | Ringkasan satu layar: outstanding, debitur, SML, NPL, disburse bulan ini, realisasi per sumber, berkas SLA, tiga bulan terakhir, dan wilayah yang perlu perhatian |
| **Summary** | Kartu KPI dibanding target, grafik pertumbuhan harian, dan peta capaian per wilayah |
| **Performance** | Pertumbuhan outstanding harian, kuadran dan produktivitas RM |
| **Portofolio** | Pohon segmen (komersial, subsidi, secondary, refinancing, dan lainnya) beserta kualitas kreditnya |
| **Realisasi** | Realisasi bulanan per sumber, bisa dilihat per wilayah dan kantor cabang |
| **SLA** | Progres berkas dari prakarsa, analisa, sampai putusan, serta berkas yang melewati batas waktu |

Fitur lain: filter wilayah, cabang, dan bulan yang tersimpan di alamat halaman; **Atur panel** untuk menyusun ulang tampilan; dan **Tanya data** untuk pertanyaan seperti "wilayah mana NPL tertinggi?".

## Menjalankan di komputer

Situs ini statis, tanpa proses build.

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Dibangun dengan

JavaScript (ES modules) · Chart.js · chartjs-plugin-datalabels · HTML · CSS · GitHub Pages

Data dummy dibuat dengan pipeline Python dari struktur laporan harian, lalu dipadatkan menjadi file JSON di folder `data/`.
