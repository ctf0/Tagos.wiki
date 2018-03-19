- config
```php
'controller' => 'TagController',
```

- controller
```php
namespace App\Http\Controllers;

use Mcamara\LaravelLocalization\Facades\LaravelLocalization;
use ctf0\Tager\Controllers\TagosController;

class TagController extends TagosController
{
    public function __construct()
    {
        parent::__construct();

        $this->middleware('auth')->except(['index', 'show']);

        $this->locales = array_keys(LaravelLocalization::getSupportedLocales());
    }
}
```