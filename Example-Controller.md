- config
```php
'controller' => 'TagController',
```

- controller
```php
namespace App\Http\Controllers;

use Mcamara\LaravelLocalization\Facades\LaravelLocalization;
use ctf0\Tager\Controllers\TagController as Tags;

class TagController extends Tags
{
    public function __construct()
    {
        parent::__construct();

        $this->middleware('auth')->except(['index', 'show']);

        $this->locales = array_keys(LaravelLocalization::getSupportedLocales());
    }
}
```