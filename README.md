# Türkiye İl / İlçe / Mahalle SQL Veri Seti

Bu repo, Türkiye'nin il, ilçe ve mahalle verilerini SQL formatında içerir.

Veri yapısı üç temel tablo üzerinden kurgulanmıştır:

* `adres_il`
* `adres_ilce`
* `adres_mahalle`

## İçerik

### `adres_il`

İl bilgilerini tutar.

| Alan   | Tip            | Açıklama |
| ------ | -------------- | -------- |
| `id`   | `INT`          | İl ID    |
| `name` | `VARCHAR(100)` | İl adı   |

### `adres_ilce`

İlçeleri tutar.

| Alan    | Tip            | Açıklama                    |
| ------- | -------------- | --------------------------- |
| `id`    | `INT`          | İlçe ID                     |
| `il_id` | `INT`          | Bağlı olduğu ilin ID değeri |
| `name`  | `VARCHAR(100)` | İlçe adı                    |

### `adres_mahalle`

Mahalle bilgilerini tutar.

| Alan      | Tip            | Açıklama                       |
| --------- | -------------- | ------------------------------ |
| `id`      | `INT`          | Mahalle ID                     |
| `ilce_id` | `INT`          | Bağlı olduğu ilçenin ID değeri |
| `name`    | `VARCHAR(150)` | Mahalle adı                    |

## İlişki Yapısı

```sql
adres_il.id -> adres_ilce.il_id
adres_ilce.id -> adres_mahalle.ilce_id
```

## Kullanım

SQL dosyasını veritabanına aktararak doğrudan kullanabilirsiniz.

```sql
SOURCE veritabani.sql;
```

## Örnek Sorgu

Bir mahallenin bağlı olduğu ilçe ve ili getirmek için:

```sql
SELECT 
    m.name AS mahalle,
    i.name AS ilce,
    il.name AS il
FROM adres_mahalle m
JOIN adres_ilce i ON m.ilce_id = i.id
JOIN adres_il il ON i.il_id = il.id;
```

Belirli bir ile ait ilçeleri listelemek için:

```sql
SELECT 
    i.name AS ilce
FROM adres_ilce i
JOIN adres_il il ON i.il_id = il.id
WHERE il.name = 'Adana';
```

Belirli bir ilçeye ait mahalleleri listelemek için:

```sql
SELECT 
    m.name AS mahalle
FROM adres_mahalle m
JOIN adres_ilce i ON m.ilce_id = i.id
WHERE i.name = 'Seyhan';
```

## Özellikler

* Türkiye il, ilçe ve mahalle verilerini içerir
* İlişkisel veritabanı yapısına uygundur
* Türkçe karakter desteği içerir
* Uygulama ve adres projelerinde kullanılabilir
* Kolay sorgulanabilir sade tablo yapısına sahiptir

## Kullanım Alanları

Bu veri seti aşağıdaki projelerde kullanılabilir:

* E-ticaret adres sistemleri
* Form ve kayıt ekranları
* Lokasyon bazlı filtreleme sistemleri
* CRM ve ERP projeleri
* Mobil ve web uygulamaları

## 🐘 PHP (PDO) Örnekleri

### Veritabanı Bağlantısı

```php
<?php
$pdo = new PDO("mysql:host=localhost;dbname=test;charset=utf8mb4", "root", "");
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
?>
```

### İl Listeleme

```php
$stmt = $pdo->query("SELECT * FROM adres_il ORDER BY name ASC");
$iller = $stmt->fetchAll(PDO::FETCH_ASSOC);

foreach ($iller as $il) {
    echo $il['name'] . "<br>";
}
```

### İlçeleri Getirme (il_id ile)

```php
$il_id = 1;

$stmt = $pdo->prepare("SELECT * FROM adres_ilce WHERE il_id = ?");
$stmt->execute([$il_id]);
$ilceler = $stmt->fetchAll(PDO::FETCH_ASSOC);
```

### Mahalleleri Getirme (ilce_id ile)

```php
$ilce_id = 1104;

$stmt = $pdo->prepare("SELECT * FROM adres_mahalle WHERE ilce_id = ?");
$stmt->execute([$ilce_id]);
$mahalleler = $stmt->fetchAll(PDO::FETCH_ASSOC);
```

---

## 🚀 Laravel Örnekleri

### Model Oluşturma

```bash
php artisan make:model Il
php artisan make:model Ilce
php artisan make:model Mahalle
```

### Model Tanımları

#### Il.php

```php
class Il extends Model
{
    protected $table = 'adres_il';

    public function ilceler()
    {
        return $this->hasMany(Ilce::class, 'il_id');
    }
}
```

#### Ilce.php

```php
class Ilce extends Model
{
    protected $table = 'adres_ilce';

    public function il()
    {
        return $this->belongsTo(Il::class, 'il_id');
    }

    public function mahalleler()
    {
        return $this->hasMany(Mahalle::class, 'ilce_id');
    }
}
```

#### Mahalle.php

```php
class Mahalle extends Model
{
    protected $table = 'adres_mahalle';

    public function ilce()
    {
        return $this->belongsTo(Ilce::class, 'ilce_id');
    }
}
```

---

### Kullanım Örnekleri

#### Tüm illeri çekme

```php
$iller = Il::all();
```

#### Bir ilin ilçeleri

```php
$il = Il::find(1);
$ilceler = $il->ilceler;
```

#### Bir ilçenin mahalleleri

```php
$ilce = Ilce::find(1104);
$mahalleler = $ilce->mahalleler;
```

#### İli + ilçeleri + mahalleleri birlikte çekme

```php
$veri = Il::with('ilceler.mahalleler')->get();
```

