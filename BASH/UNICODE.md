### 1. Detect Non-ASCII Characters (Unicode)

Mencari karakter di luar rentang ASCII pada sebuah file.

**Command:**

```
grep -nP '[^\x00-\x7F]' verify.eml
```

**Penjelasan:**

|Sintaks|Fungsi|
|---|---|
|`grep`|Mencari teks atau pola|
|`-n`|Menampilkan nomor baris|
|`-P`|Mengaktifkan regex PCRE|
|`[...]`|Character class|
|`^`|Negasi di dalam character class, berarti selain|
|`\x00-\x7F`|Rentang karakter ASCII|
|`[^\x00-\x7F]`|Karakter selain ASCII|
|`verify.eml`|File yang diperiksa|

**Catatan:**

- ASCII standar memiliki rentang `0x00–0x7F`.
    
- Karakter di luar rentang tersebut dapat berupa karakter Unicode.
    
- Berguna untuk mendeteksi homoglyph atau karakter non-ASCII yang menyamar sebagai karakter Latin.
    

---

## URL Encoding

### 2. Percent-Encoding

Metode untuk merepresentasikan byte dalam URL menggunakan format `%XX`, dengan `XX` berupa dua digit hexadecimal.

**Tabel Percent-Encoding:**

|Character|Percent-Encoding|
|---|---|
|Space|`%20`|
|`!`|`%21`|
|`"`|`%22`|
|`#`|`%23`|
|`$`|`%24`|
|`%`|`%25`|
|`&`|`%26`|
|`'`|`%27`|
|`(`|`%28`|
|`)`|`%29`|
|`*`|`%2A`|
|`+`|`%2B`|
|`,`|`%2C`|
|`-`|`%2D`|
|`.`|`%2E`|
|`/`|`%2F`|
|`0–9`|`%30–%39`|
|`:`|`%3A`|
|`;`|`%3B`|
|`<`|`%3C`|
|`=`|`%3D`|
|`>`|`%3E`|
|`?`|`%3F`|
|`@`|`%40`|
|`A–Z`|`%41–%5A`|
|`[`|`%5B`|
|`\`|`%5C`|
|`]`|`%5D`|
|`^`|`%5E`|
|`_`|`%5F`|
|`` ` ``|`%60`|
|`a–z`|`%61–%7A`|
|`{`|`%7B`|
|`\|`|`%7C`|
|`}`|`%7D`|
|`~`|`%7E`|
|TAB|`%09`|
|Line Feed (`\n`)|`%0A`|
|Carriage Return (`\r`)|`%0D`|

### 3. Contoh URL Decoding

**Encoded:**

```
%27%20OR%20%28SELECT%20substr%28password%2C2%2C1%29%29
```

**Decoded:**

```
' OR (SELECT substr(password,2,1))
```

### 4. Hal yang Perlu Diingat

- `%XX` menggunakan hexadecimal.
    
- Hexadecimal bersifat case-insensitive: `%7B` sama dengan `%7b`.
    
- Tidak semua karakter wajib di-encode dalam setiap konteks URL.
    
- `+` dapat merepresentasikan spasi dalam form URL encoding (`application/x-www-form-urlencoded`), tetapi dalam percent-encoding biasa, `%20` adalah representasi spasi.
    
- URL decoding membantu membaca parameter HTTP yang ditemukan dalam analisis PCAP.