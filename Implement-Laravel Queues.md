Laravel raises events during the registration process. Whenever a new user is registered, an event is fired which is listened by the `Class::SendEmailVerificationNotification`. We can find this event in the `EventServiceProvider.php` file under the `app/Providers` directory

### Creating Listener Class
In Laravel, Event listeners receive the event instance in their handle method. Within the `handle` method, we may perform any actions necessary to respond to the event. Let's create a listener class using the Artisan CLI:

```
php artisan make:listener EmailVerificationListener
```

We will handle the event within the `handle` function. From `handle` method, we need to dispatch our mailing job so our file will look like this-
```
<?php
namespace App\Listeners;
use Illuminate\Auth\Events\Registered;
use App\Jobs\EmailVerification;
class EmailVerificationListener
{
    /**
     * Handle the event.
     *
     * @param  object  $event
     * @return void
     */
    public function handle(Registered $event)
    {
        EmailVerification::dispatch($event);
    }
}
```

Add EmailVerificationListener to listen for the registration event in EventServiceProvider

```
...
use App\Listeners\EmailVerificationListener;
class EventServiceProvider extends ServiceProvider
{
    /**
     * The event listener mappings for the application.
     *
     * @var array
     */
    protected $listen = [
        Registered::class => [
            EmailVerificationListener::class,
        ],
    ];
...
```

### Creating Jobs
We can generate the EmailVerification job using the Artisan CLI:

```
php artisan make:job EmailVerification
```
Let's create a verification link through `temporarySignedRoute` method using `URL` facade, which is sent to the user's email.

```
<?php
namespace App\Jobs;
use Illuminate\Bus\Queueable;
use Illuminate\Queue\SerializesModels;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use App\Mail\EmailVerification as EmailVerificationMailable;
use Mail;
use Illuminate\Support\Facades\URL;
use Illuminate\Support\Carbon;
class EmailVerification implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
    protected $event;
    /**
     * Create a new job instance.
     *
     * @return void
     */
    public function __construct($event)
    {
        $this->event = $event;
    }
     /**
     * Execute the job.
     *
     * @return void
     */
    public function handle()
    {
        $link = URL::temporarySignedRoute(
            'verification.verify', Carbon::now()->addMinutes(60),['id' => $this->event->user->id]
        );
        Mail::to($this->event->user->email)->queue(new EmailVerificationMailable($link));
    }
}
```

### Creating Mailable Class

```
php artisan make:mail EmailVerification
```

```
<?php
namespace App\Mail;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;
use Illuminate\Contracts\Queue\ShouldQueue;
class EmailVerification extends Mailable
{
    use Queueable, SerializesModels;
    protected $link;
    /**
     * Create a new message instance.
     *
     * @return void
     */
    public function __construct($link)
    {
        $this->link = $link;
    }
     /**
     * Build the message.
     *
     * @return $this
     */
    public function build()
    {
        return $this->view('email.emailVerificationMail')
            ->subject("Verify Email Address")
            ->with([
                'link' => $this->link,
            ]);
    }
}
```

Let's create a template for our email, we will store the template in email dir under the `resources/views` folder. I have already created this template on [Codepen](https://codepen.io/ankitjain28/pen/XOxWgL). Let's add it in `EmailVerification` mailable class to build the template of the email.

### Setup Queue Driver

we will set queue driver "database". We can also define driver as redis but we are using database driver in this tutorial. Read more about queue driver from Laravel Docs. Add this in `.env` file and make sure to change the `APP_URL` from `http://localhost` to `http://localhost:8000` else queue workers send the incorrect verification link which results in the Invalid Signature.

```
QUEUE_CONNECTION=database
APP_URL=http://localhost:8000
```
After that, we need to generate migrations and create tables for the queue. So let's run below command for queue database tables:

```
php artisan queue:table

php artisan migrate
```

### Testing

Now, open two terminals, one for running laravel development server and one for running the queue worker. Laravel includes a queue worker that will process new jobs as they are pushed onto the queue. Run these commands to run both laravel server and queue worker.

```
# Development Server
php artisan serve
# Queue Worker
php artisan queue:work
```

