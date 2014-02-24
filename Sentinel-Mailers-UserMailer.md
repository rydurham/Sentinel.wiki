Sentinel\Mailers\UserMailer
===============






* Class name: UserMailer
* Namespace: Sentinel\Mailers
* Parent class: [Sentinel\Mailers\Mailer](Sentinel-Mailers-Mailer.md)







Methods
-------


### \Sentinel\Mailers\UserMailer::subscribe()

```
void Sentinel\Mailers\UserMailer::\Sentinel\Mailers\UserMailer::subscribe()(\Sentinel\Mailers\[type] $events)
```

Outline all the events this class will be listening for.



* Visibility: **public**

#### Arguments

* $events **Sentinel\Mailers\[type]**



### \Sentinel\Mailers\UserMailer::welcome()

```
bool Sentinel\Mailers\UserMailer::\Sentinel\Mailers\UserMailer::welcome()(string $email, int $userId, string $activationCode)
```

Send a welcome email to a new user.



* Visibility: **public**

#### Arguments

* $email **string**
* $userId **int**
* $activationCode **string**



### \Sentinel\Mailers\UserMailer::forgotPassword()

```
bool Sentinel\Mailers\UserMailer::\Sentinel\Mailers\UserMailer::forgotPassword()(string $email, int $userId, string $resetCode)
```

Email Password Reset info to a user.



* Visibility: **public**

#### Arguments

* $email **string**
* $userId **int**
* $resetCode **string**



### \Sentinel\Mailers\UserMailer::newPassword()

```
bool Sentinel\Mailers\UserMailer::\Sentinel\Mailers\UserMailer::newPassword()(string $email, $newPassword)
```

Email New Password info to user.



* Visibility: **public**

#### Arguments

* $email **string**
* $newPassword **mixed**



### \Sentinel\Mailers\Mailer::sendTo()

```
mixed Sentinel\Mailers\Mailer::\Sentinel\Mailers\Mailer::sendTo()($email, $subject, $view, $data)
```





* Visibility: **public**
* This method is defined by [Sentinel\Mailers\Mailer](Sentinel-Mailers-Mailer.md)

#### Arguments

* $email **mixed**
* $subject **mixed**
* $view **mixed**
* $data **mixed**


