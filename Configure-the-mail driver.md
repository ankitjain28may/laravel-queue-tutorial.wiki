Let's create a Mail driver for our laravel application. Laravel supports both SMTP and PHP's "mail" function. By default, Laravel is set up for SMTP mail. Let's create SMTP Relay to get the SMTP configuration to easily integrate email service with our laravel application.

Add mail credentials in .env file along with its respective keys as mentioned below.
```
MAIL_DRIVER=smtp
MAIL_HOST=smtp.sendgrid.net
MAIL_PORT=25
MAIL_USERNAME=apikey
MAIL_PASSWORD=<PASSWORD>
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS=ankitjain28may77@gmail.com
MAIL_FROM_NAME="Ankit Jain"
```