### Events

Sentinel triggers events when certain actions are taken - you can extend the package's behaviour by setting up your own [event listeners](http://laravel.com/docs/events) to provide custom functionality. 

These are the events triggered by Sentinel. 

| Event Name                   |  Available Data    |
| ------------------------------------------------- |
| sentinel.user.login          | userId, email      |
| sentinel.user.logout         |                    |
| sentinel.user.registered     | userId, email, activationCode |
| sentinel.user.updated        | userId             |
| sentinel.user.destroyed      | userId             |
| sentinel.user.activated      | userId |
| sentinel.user.resend         | userId, email, activationCode |
| sentinel.user.forgot         | userId, email, resetCode |
| sentinel.user.newpassword    | email, newPassword |
| sentinel.user.passwordchange | userId |
| sentinel.user.suspended      | userId |
| sentinel.user.unsuspended    | userId |
| sentinel.user.banned         | userId |
| sentinel.group.created       |        |
| sentinel.group.updated       | groupId |
| sentinel.group.destroyed     | groupId |


## Default Listeners: 
As of version 1.4, Sentinel has these built in listeners.  They can be deactivated by creating another listener with a higher priority that returns ```false```. 

__User Mailer Event Listeners__
```php
$events->listen('user.register',    'Sentinel\Mailers\UserMailer@welcome', 10);
$events->listen('user.resend',      'Sentinel\Mailers\UserMailer@welcome', 10);
$events->listen('user.forgot',      'Sentinel\Mailers\UserMailer@forgotPassword', 10);
$events->listen('user.newpassword', 'Sentinel\Mailers\UserMailer@newPassword', 10);
```

__User Login Event Listener__
```php
Event::listen('sentinel.user.login', function($userId, $email)
{
    Session::put('userId', $userId);
    Session::put('email', $email);
}, 10);
```

__User logout Event Listener__
```php
Event::listen('sentinel.user.logout', function()
{
    Session::flush();
}, 10);
```
    
