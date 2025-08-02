# 📦 JsonStorage

**JsonStorage** is a lightweight Laravel utility for storing, reading, writing, and paginating data in JSON files. It provides a simple and fluent API to treat JSON files like mini-databases, and integrates natively with Laravel collections and pagination.

---

## 🚀 Features

- ✅ Auto-creates directory and file if not exists
- ✅ Read/Write JSON from string or array
- ✅ Convert content to `array`, `object`, or JSON string
- ✅ Laravel-style pagination with `LengthAwarePaginator`
- ✅ Simple and chainable API

---

## 🛠 Requirements

- PHP >= 8.1
- Laravel >= 9.x

---

## 📥 Installation

Install manually (or via Composer if packaged):

```bash
composer require devinosh/laravel-json-storage
```

## 🧱 Usage
✅ Create Instance

```php
use Devinosh\JsonStorage\JsonStorage;

$storage = new JsonStorage(storage_path('json'), 'users.json');
```
If the directory or file doesn’t exist, they will be created automatically.

## 📤 Insert Data
From JSON string:
```php
$storage->insertJsonData('{"name": "Ali"}')->save();
```
From Array:
```php
$storage->insertArrayData([
    ['id' => 1, 'name' => 'Ali'],
    ['id' => 2, 'name' => 'Sara'],
])->save();
```
## 📥 Read Data
Get raw content:
```php
$storage->loadFile()->get();
```
Convert to array:
```php
$data = $storage->toArray();
```
Convert to object:
```php
$object = $storage->toObject();
```
Convert to JSON string:
```php
$json = $storage->toJson();
```
## 🧹 Clean File
This clears the file and resets its contents to an empty array:
```php
$storage->clean();
```

Use Laravel’s LengthAwarePaginator for pagination:
```php
$paginator = $storage->paginate(page: 1, limit: 10, type: 'array');

foreach ($paginator as $item) {
    echo $item['name'];
}
```
Parameters

- $page (int): Current page

- $limit (int): Items per page

- $type (string): 'array' or 'object'

🔍 Example Output
```php
[
  { "id": 1, "name": "Ali" },
  { "id": 2, "name": "Sara" }
]

```
Pagination returns standard Laravel paginated data:

```php
$paginator->total();         // Total items
$paginator->currentPage();   // Current page
$paginator->lastPage();      // Last page number
$paginator->items();         // Current page items

```

## 📄 Class Overview (PHPDoc Summary)

```php
JsonStorage::__construct(string $path, string $filename)
JsonStorage::insertJsonData(string $json): static
JsonStorage::insertArrayData(array $data): static
JsonStorage::save(): void
JsonStorage::loadFile(): static
JsonStorage::clean(): void
JsonStorage::get(): mixed
JsonStorage::toArray(): array
JsonStorage::toObject(): object
JsonStorage::toJson(): string
JsonStorage::paginate(int $page, int $limit, string $type): LengthAwarePaginator

```
