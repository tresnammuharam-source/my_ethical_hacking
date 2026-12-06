# Google Dorking

## what is google dorking?

Google Dorking atau Google Hacking adalah teknik menggunakan operator pencarian khusus di Google untuk menemukan informasi secara lebih spesifik. Teknik ini memanfaatkan cara Google mengindeks halaman website dan dokumen yang dapat diakses publik.

Google Dorking bukan aktivitas meretas sistem. Ini adalah teknik pencarian informasi. Namun, hasil pencarian bisa mengungkap informasi sensitif sehingga penggunaannya harus memperhatikan izin, privasi, dan hukum.

- Operator script google dorking:

| Operator | Fungsi	| Contoh |
| --- | --- | --- |
| site:	| Membatasi domain	| site:example.com |
| filetype:	| Mencari tipe dokumen |	filetype:pdf |
| intitle:	| Mencari kata pada judul |	intitle:report |
| inurl:	| Mencari kata pada URL |	inurl:login |
| intext:	| Mencari kata dalam isi halaman |	intext:"annual report" |
| "..."	| Mencari frasa persis |	"security policy" |
| -	| Mengecualikan kata	security | -news |
| OR	| Mencari salah satu istilah |	security OR cybersecurity |
| after: | Membatasi tanggal setelah |	after:2025-01-01 |
| before:	| Membatasi tanggal sebelum |	before:2026-01-01 |

- Alur kerja OSINT for google dorking

Berikut alur yang saya sarankan ketika melakukan investigasi keamanan secara profesional.
1. *Define Objective*

   Tentukan tujuan investigasi dan batasan target.
3. *Identify Target*
   
   Tentukan domain atau organisasi yang menjadi objek penelitian.
4. *Information Gathering*
   
   Gunakan Google Dorking untuk menemukan informasi publik.
5. *Data Classification*
   
   Kelompokkan hasil menjadi informasi umum, teknis, dan berpotensi sensitif.
6. *Verification*
   
   Verifikasi informasi menggunakan sumber publik lainnya.
7. *Risk Assessment*
   
   Tentukan apakah informasi tersebut menimbulkan risiko keamanan.
8. *Reporting*
   
   Buat laporan temuan, bukti, dampak, dan rekomendasi mitigasi.

Untuk standar pengujian keamanan, kamu bisa mempelajari OWASP Web Security Testing Guide, bagian Search Engine Reconnaissance for Information Leakage

- Tools Pendukung

> https://www.exploit-db.com/google-hacking-database?utm_source=chatgpt.com
Kumpulan query Google Dorking yang dikategorikan berdasarkan jenis informasi dan temuan keamanan.

> https://osintframework.com/?utm_source=chatgpt.com
Direktori berbagai tools untuk investigasi OSINT, mulai dari domain, email organisasi, username publik, hingga teknologi website.

> https://owasp.org/projects/web-security-testing-guide?utm_source=chatgpt.com
Panduan untuk melakukan reconnaissance dan mengidentifikasi kebocoran informasi melalui mesin pencari.

## Praktik Google Dorking

Misi:

Melakukan identifikasi jejak digital sebuah organisasi melalui informasi yang tersedia secara publik.

Tools:
- Google Search
- Google Dorking
- Spreadsheet untuk pencatatan hasil
Target latihan: example.com (domain contoh yang aman untuk latihan pencarian).

Digital footprint adalah jejak informasi digital yang dapat ditemukan dari aktivitas atau keberadaan seseorang maupun organisasi di internet.

Dalam konteks perusahaan, kita akan mencari lima kategori informasi:
Kategori	Contoh informasi
Organization	Profil dan identitas perusahaan
Website	Domain dan halaman publik
Documents	PDF, laporan, presentasi
Technology	Teknologi yang disebutkan secara publik
Exposure	Informasi yang berpotensi menimbulkan risiko

Sebagai OSINT Analyst, kita tidak langsung menganggap semua informasi publik sebagai kerentanan.

Kita harus membedakan:
- Informasi publik yang memang sengaja dipublikasikan.
- Informasi yang tidak sensitif tetapi berguna untuk reconnaissance.
- Informasi sensitif yang mungkin terekspos tanpa sengaja.

Langkah 1. Buka Google Search.

Langkah 2. Masukkan query berikut:
GOOGLE DORK QUERY 01

site:example.com
 Copy query Search

Langkah 3. Perhatikan hasil pencariannya.

Coba identifikasi:
1. Apakah Google menemukan halaman dari domain tersebut?
2. Apa saja judul halaman yang muncul?
3. Apakah ada halaman yang menjelaskan profil organisasi?
4. Apakah ada halaman dokumentasi atau informasi lainnya?
Langkah 4. Catat hasil pencarianmu.

Gunakan format sederhana:
Parameter	Hasil pengamatan
Target domain	example.com
Jumlah hasil	Isi sesuai Google
Halaman ditemukan	Isi judul halaman
Informasi penting	Isi temuan
Kesimpulan	Isi analisismu

Catatan: Jumlah hasil Google bersifat perkiraan dan dapat berubah.
3. Praktik kedua — Document Discovery
Task 02
 Mencari dokumen yang terindeks.

Sekarang kita ingin mengetahui apakah suatu organisasi memiliki dokumen yang bisa ditemukan melalui mesin pencari.

Coba query ini:
Query 02 — PDF
site:example.com filetype:pdf
Cari PDF di Google 
Query 03 — DOCX
site:example.com filetype:docx
Cari DOCX di Google 
Query 04 — XLSX
site:example.com filetype:xlsx
Cari XLSX di Google 
Pertanyaan analisis:
- Apakah terdapat dokumen?
- Apa jenis dokumen yang ditemukan?
- Apa kegunaan dokumen tersebut?
- Apakah dokumen memang ditujukan untuk publik?
Kita belum perlu mengunduh dokumen apa pun.
4. Praktik ketiga — Organization Information
Task 03
 Mengidentifikasi informasi organisasi.

Gunakan tiga query berikut:
site:example.com "about us"

site:example.com "privacy policy"

site:example.com "terms and conditions"


Tujuannya untuk mengenali:
- Identitas organisasi.
- Kebijakan privasi.
- Ketentuan layanan.
- Informasi legal dan operasional.
Dari sini kita mulai membangun profil digital organisasi.
5. Praktik keempat — Membuat Digital Footprint Map
Setelah tiga latihan di atas, kita akan mengelompokkan hasil pencarian.

Berikut struktur laporan yang nantinya akan kita gunakan:
Digital Footprint Investigation Report

1. Target Information — Identitas domain dan organisasi.
2. Public Web Presence — Halaman website yang ditemukan.
3. Public Documents — Dokumen yang terindeks.
4. Organizational Information — Profil dan informasi legal.
5. Security Observation — Potensi risiko dari informasi yang ditemukan.
6. Conclusion & Recommendation — Kesimpulan dan rekomendasi.
Output akhir pembelajaran
Laporan OSINT sederhana yang bisa menjadi bagian dari portfolio cybersecurity.


## Finding Atribut /  infromasi apa saja yang harus ada di sitiap informasi temuan

| Atribut |	Contoh |
| --- | --- |
| Finding ID |	F-001 |
| Tanggal ditemukan	| 6 Desember 2026 |
| Tanggal peristiwa |	31 Oktober 1999 |
| Temuan |	FIERA dilaporkan terbentuk |
| Sumber & status	| URL artikel, terverifikasi silang / belum terverifikasi |

Kemudian, untuk setiap hubungan, beri status:
- Confirmed
   Didukung bukti yang memadai.
- Hypothesis
   Dugaan yang masih harus diuji.
- Disproven
   Sudah terbukti tidak tepat.

## Historical Investigation
alat penyusun temuan informasi dan tersusun berdasarkan timeline yang nantinya menjadi cerita dalam satu rangkaian fakta

| nama alat | link |
| --- | --- |
| Trace | https://www.traceosint.com/?utm_source=chatgpt.com or https://github.com/denoflore/trace?utm_source=chatgpt.com |
| Maltego | https://www.maltego.com/graph/?utm_source=chatgpt.com&utm_campaign=get_demo_poi_lp |
| Obsidian | https://obsidian.md/#utm_source=chatgpt.com |

### Use Trace

- Evidence — menyimpan setiap bukti dan URL sumber.
- Entities — mencatat orang, band, tempat, media, lagu, dan organisasi.
- Relationships — menghubungkan entitas berdasarkan bukti.
- Timeline — menyusun peristiwa berdasarkan tanggal kejadian.
- Investigation Graph — memperlihatkan keseluruhan cerita dan celah informasi.

