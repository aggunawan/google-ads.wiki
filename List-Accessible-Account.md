## Kegunaan

Mengambil list Akun Google Ads yang dapat digunakan untuk operasi selanjutnya berdasarkan OAuth yang aktif di config.

## Methods

### `index(): \Illuminate\Support\Collection`

Mengambil list `resource_name` akun Google Ads. Contoh: 

```php
use Aggunawan\GoogleAds\Account\AccessibleAccount;

$object = new AccessibleAccount;
$listOfResourcesName = $object->index();

dd($listOfResourcesName)
```

### `show(string $resourceName): \Illuminate\Support\Collection`

Mengambil informasi akun dari `$resourceName` yang diberikan. Contoh:

```php
use Aggunawan\GoogleAds\Account\AccessibleAccount;

$object = new AccessibleAccount;
$account = $object->show('customers/xxxxxxxxx');
dd($account);
```