# 🚀 Candidate Test - Fullstack Developer

**Candidate:** Arif Budiman  
**Role:** Fullstack Developer

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit%20Site-blue?style=for-the-badge)](https://arifcom.github.io)  
[![GitHub](https://img.shields.io/badge/GitHub-View%20Profile-black?style=for-the-badge)](https://github.com/arifcom)  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/arifcom)

---

## 🗄️ 1. Database (SQL)

### Point A
*Munculkan kota yang populasi penduduknya lebih dari 500 dan output dari query tersebut.*
```sql
SELECT Name, Population 
FROM City 
WHERE Population > 500;
```

### Point B
*Munculkan kota yang tidak mempunyai gedung dan output dari query tersebut.*
```sql
SELECT City.Name
FROM City
LEFT JOIN Building ON City.CityID = Building.CityID
WHERE Building.BuildingID IS NULL;
```

### Point C
*Munculkan negara yang mempunyai kota dengan populasi kurang dari 500 dan output dari query tersebut.*
```sql
SELECT DISTINCT Country.Name
FROM Country
JOIN City ON Country.CountryID = City.CountryID
WHERE City.Population < 500;
```

### Point D
*Munculkan gedung yang terdapat di negara Indonesia dan Malaysia dan output dari query tersebut.*
```sql
SELECT 
    Building.Name AS BuildingName, 
    City.Name AS CityName, 
    Country.Name AS CountryName
FROM Building
JOIN City ON Building.CityID = City.CityID
JOIN Country ON City.CountryID = Country.CountryID
WHERE Country.Name IN ('Indonesia', 'Malaysia');
```

### Point E
*e)	Munculkan gedung  yang terdapat di negara Indonesia dan Malaysia serta mempunyai tinggi lebih dari 40 lantai dan output dari query tersebut.*
```sql
SELECT 
    Building.Name AS BuildingName, 
    Building.Floors,
    Country.Name AS CountryName
FROM Building
JOIN City ON Building.CityID = City.CityID
JOIN Country ON City.CountryID = Country.CountryID
WHERE Country.Name IN ('Indonesia', 'Malaysia')
  AND Building.Floors > 40;
```

## 🗄️ 2. Coding (PHP)

### Point A
```php
<?php
$tinggi = 5;

for ($i = 1; $i <= $tinggi; $i++) {
    for ($j = 1; $j <= $i; $j++) {
        echo "*";
    }
    echo "<br>";
}
?>
```

### Point B
```php
<?php
$tinggi = 5;

for ($i = 1; $i <= $tinggi; $i++) {
    for ($j = 5; $j >= $i; $j--) {
        echo $j . " ";
    }
    echo "<br>";
}
?>
```

### Point C
```php
<?php
$jumlah_baris = 5;

for ($i = 1; $i <= $jumlah_baris; $i++) {
    $angka = 1;
    for ($j = 1; $j <= $i; $j++) {
        echo $angka . " ";
        $angka += 2;
    }
    echo "<br>";
}
?>
```

### Point D
```php
<?php
$n = 3;

for ($i = 1; $i <= $n; $i++) {
    for ($j = $n; $j >= $i; $j--) {
        echo $j . " ";
    }
    echo "<br>";
}

for ($i = 2; $i <= $n; $i++) {
    for ($j = $n; $j >= ($n - $i + 1); $j--) {
        echo $j . " ";
    }
    echo "<br>";
}
?>
```

### Point E
```php
<?php
$jumlah_yang_dicari = 5;
$hitungan = 0;
$angka = 2;

while ($hitungan < $jumlah_yang_dicari) {
    $prima = true;

    for ($i = 2; $i <= sqrt($angka); $i++) {
        if ($angka % $i == 0) {
            $prima = false;
            break;
        }
    }

    if ($prima) {
        echo $angka . " ";
        $hitungan++;
    }

    $angka++;
}
?>
```

---
*Thank you for reviewing my submission.*