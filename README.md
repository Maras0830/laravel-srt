# Laravel SRT

## SRT = Service + Repository + Transformer
Generator tool

---

## 版本升級說明（v2.0.0）

> **v2.0.0 是 breaking release**：專案如果還鎖在 `^1.0`，`composer update` 不會升到 v2，原本的行為完全不變。

### 支援範圍

| | v1.x | v2.0.0 |
|---|---|---|
| Laravel (`illuminate/database`, `illuminate/pagination`) | 5.x – 11.x | 5.x – **13.x** |
| `league/fractal` | 0.17.x | 0.17.x – **0.21.x** |
| PHP | 未限制 | **>= 7.1**；搭配 fractal 0.20+ 需 **>= 7.4** |

### 升級會影響什麼

1. **`league/fractal` 可能被一起升到 0.20+**。從 0.20 起，fractal 的屬性和方法都加上了型別。下面兩種寫法會在載入 class 時直接 Fatal error：

   ```php
   // ❌ 0.20+ 會報錯：Type of UserTransformer::$availableIncludes must be array
   protected $availableIncludes = ['roles'];
   protected $defaultIncludes = ['profile'];

   // ✅ 改成有型別的宣告
   protected array $availableIncludes = ['roles'];
   protected array $defaultIncludes = ['profile'];
   ```

   有覆寫 fractal 方法的自訂類別（自訂 `Serializer`，或 Transformer 覆寫 `getAvailableIncludes()`、`item()`、`collection()` 等），也要補上和 fractal 相同的回傳型別。例如 `public function getAvailableIncludes(): array`。

2. **`TransformerCollectionTrait`** 的 `transCollection()`、`transCollectionGroup()`，參數改成明確的 nullable（`?TransformerAbstract`）。呼叫方式不變；這個改動只是為了避免 PHP 8.4 的 deprecation 警告。

3. 套件本身的 API 和 artisan 指令（`make:service`、`make:repository`、`make:transformer`、`make:srt`）都沒有變動。

### 升級步驟

```shell
$ composer require maras0830/laravel-srt:^2.0 -W
$ grep -rnE 'protected \$(availableIncludes|defaultIncludes) =' app/   # 找出要補型別的地方
```

如果專案暫時不能改 Transformer，可以先把 fractal 鎖在舊版：`composer require league/fractal:~0.19.2`。

---

## Installation

```shell
$ composer require maras0830/laravel-srt
```

## USAGE

### Make Service
```
$ php artisan make:service UserService
```

### Make Repository
```
$ php artisan make:repository UserRepository
```

### Make Transformer
```
$ php artisan make:transformer UserTransformer
```

### Make Service+Repository+Transformer
```
$ php artisan make:srt User
```

### Eager query check & Strict Mode

in your CustomerTransformer file
```php
public function __construct()
{
	// set your eager query required relations.
    $this->setRequiredRelations(['notificationable']);

    // false: laravel-srt log warning when you forgot eager query( ->with(['notificationable']) )
    // true: laravel-srt throw TransformerException when you forgot eager query( ->with(['notificationable']) )
    $this->setStrictMode(false);
}
```

