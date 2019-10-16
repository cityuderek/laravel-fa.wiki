Welcome to the laravel-fa wiki!


Features:
- Inject API return code class
//// app/Gj/Http/GjApiRc.php
<?php
namespace App\Gj\Http;

use Fa\Http\FaApiRc;

class GjApiRc extends FaApiRc{

//// app/Providers/AppServiceProvider.php
class AppServiceProvider extends ServiceProvider
{

    /**
     * Bootstrap any application services.
     *
     * @return void
     */
    public function boot()
    {
        $this->app->bind('Fa\Http\FaApiRc', 'App\Gj\Http\GjApiRc');
        Schema::defaultStringLength(191);
    }

- varDumpToJStr($obj, $title = "", $callerOffset = 0)
Example:
`$arr = [
    "v1" => 111,
    "v2" => 222,
    "v3" => 333,
    "v4" => [
        "v5" => 555
    ]
];`
varDumpToJStr($arr);`

Log:
[2019-10-14 04:50:25] local.DEBUG: [test(TestApiController:122)]	varDumpToJStr; (type=string44), value={"v1":111,"v2":222,"v3":333,"v4":{"v5":555}}  

Coming features: