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
