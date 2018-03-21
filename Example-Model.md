- config
```php
'model' => App\ExampleModel::class,
```

- model
```php
namespace App;

use ctf0\Odin\Traits\Revisions;
use Spatie\Tags\Tag as Spatie;

class ExampleModel extends Spatie
{
    use Revisions;
}
```