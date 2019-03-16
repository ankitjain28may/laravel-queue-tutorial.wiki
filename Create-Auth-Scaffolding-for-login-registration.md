Run this command to add the Auth Scaffolding for our Laravel project.

```
php artisan make:auth
# Authentication scaffolding generated successfully.
```

## Use Email Verification feature

For using the Email verification feature, we need to make sure that our `App\User` model implements the `Illuminate\Contracts\Auth\MustVerifyEmail` contract. So open `App\User` model file and make the following changes-

```
# App\User
<?php
namespace App;
use Illuminate\Notifications\Notifiable;
use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Foundation\Auth\User as Authenticatable;
class User extends Authenticatable implements MustVerifyEmail
{
    use Notifiable;
    .
    .
    .
}
```
### Migrate the database
```
php artisan migrate
```

### Add in routes
Open web.api file under routes folder to enable this option.
```
Auth::routes(['verify' => true]);
```

### Add middleware
Laravel comes with a verified route middleware to allow access only to the verified users. So let's add this route to the home route like this-
```
Route::get('/home', 'HomeController@index')->name('home')->middleware('verified');
```

### Let's test it
```
php artisan serve
# Laravel development server started: <http://127.0.0.1:8000>
```