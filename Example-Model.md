- config
```php
'model' => App\Models\Tag::class,
```

- model
```php
namespace App\Models;

use ctf0\Odin\Traits\Revisions;
use Spatie\Tags\Tag as Spatie;

class Tag extends Spatie
{
    use Revisions;
}
```