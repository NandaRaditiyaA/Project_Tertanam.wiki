# Fuzzy Sugeno

## Context

<p align="center">
    <img src="images/Fuzzy-context.jpg">
</p>

Input merupakan 2 sensor kelembaban tanah yang telah diubah dalam bentuk persen. Berikut cara mendapatkan nilai persen dari sensor kelembaban tanah

```C++
KelembabanTanah = (1024 - nilaiSensor) / (1024/100);

// Atau juga bisa menggunakan fungsi map pada Arduino
value = nilaiSensor;
fromLow = 0;
fromHigh = 1023;
toLow = 0;
toHigh = 100;

map(value, fromLow, fromHigh, toLow, toHigh)

```

Kemudian nilai sensor akan diubah kedalam nilai fuzzy dengan metode **fuzzifikasi**. Nilai fuzzy sensor akan menentukan nilai outpout dari Kecepatan dan debit dari pompa air yang dibantu dengan **MesinInferensi**. Nilai kecepatan dari kecepatan dan debit air masih dalam variabel fuzzy sehingga perlu proses **defuzzifikasi** nilai dari bentuk fuzzy ke nilai tegas. Output merupakan nilai kecepatan dan debit air yang harus dikeluarkan oleh alat.

## Fuzzyfikasi

<p align="center">
    <img src="images/Fuzzy-fuzzyfikasi.jpg">
</p>

Untuk setiap nilai sensor akan diubah menjadi nilai fuzzy. Untuk mengubah nilai tersebut digunakan variable linguistic, berikut adalah aturannya

<center>

| Kelembaban Tanah | Variable Linguistic | Keterangan |
|------------------|---------------------|------------|
| 0-25             | Kering              | Kr         |
| 15-25            | Lembab              | Lm         |
| >= 45            | Basah               | Bs         |

</center>

Untuk menentukan nilai linguistic setiap variable digunakanlah fungsi keanggotaan.

Ketika nilai keanggotaan setiap variable linguistic dari nilai sensor telah selesai dihitung, tahap selanjutnya adalah menentukan variable linguistic dari nilai sensor dengan mengambil nilai yang terbesar dari nilai keanggotaan setiap variable linguistic.

Nilai output adalah nilai fuzzy dari sensor berupa Kering, Lembab, atau Basah.

## Mesin Inferensi

<p align="center">
    <img src="images/Fuzzy-mesin-inferensi.jpg">
</p>

Untuk setiap nilai sensor fuzzy nilainya akan diubah ke bentuk index sesui dengan urutan

> Kering = 1,
> Lembab = 2,
> Basah = 3

Kemudian nilai label tersebut akan digunakan untuk memilih nilai yang ada pada tabel berikut

<center>

| Sensor Kelembaban 1 | Sensor Kelembaban 2 | Output Debit Air | Ouput Kecepatan air |
|---------------------|---------------------|------------------|---------------------|
| Kering              | Kering              | Banyak           | Cepat               |
| Kering              | Lembab              | Banyak           | Cepat               |
| Kering              | Basah               | Banyak           | Cepat               |
| Lembab              | Kering              | Banyak           | Cepat               |
| Lembab              | Lembab              | Cukup            | Sedang              |
| Lembab              | Basah               | 0                | Mati                |
| Basah               | Kering              | 0                | Mati                |
| Basah               | Lembab              | 0                | Mati                |
| Basah               | Basah               | 0                | Mati                |

</center>

Nilai output berupa nilai linguistic debit air dan kecepatan air.

## Defuzzifikasi

<p align="center">
    <img src="images/Fuzzy-defuzzyfikasi.jpg">
</p>

Nilai outFuz merupakan nilai fuzzy atau linguistic variable yang didapat dari mesin inferensi. Tidak seperti proses fuzzy sebelumnya, nilai yang dimiliki oleh ouput debit dan kecepatan air memiliki nilai pasti berupa

```

Kecepatan Air
Cepat = 5 Detik
Sedang = 10 Detik
Lama = 15 Detik

```

```

Debit Air
Sedikit = 50 ml/s
Cukup = 150 ml/s
Banyak = 300 ml/s

```

Nilai output adalah nilai detik dan ml/s yang harus dikeluarkan oleh perangkat.