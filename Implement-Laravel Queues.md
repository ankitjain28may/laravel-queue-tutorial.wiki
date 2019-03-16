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