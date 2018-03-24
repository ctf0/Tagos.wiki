- config
```php
'model' => App\ExampleModel::class,
```

- model
```php
namespace App;

use ctf0\Odin\Traits\Revisions;
use Spatie\Tags\Tag as Spatie;
use OwenIt\Auditing\Contracts\Auditable as AuditableContract;

class ExampleModel extends Spatie implements AuditableContract
{
    use Revisions;
}
```

## Note
- for easier maintainability, anytime you want to call the tag model just use `app(config('tags.model'))` and continu like usual ex.
```php
app(config('tags.model'))->get()
//
app(config('tags.model'))->pluck('name')
//
etc..
```