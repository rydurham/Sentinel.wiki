Sentinel\Repo\User\SentryUser
===============






* Class name: SentryUser
* Namespace: Sentinel\Repo\User
* Parent class: [Sentinel\Repo\RepoAbstract](Sentinel-Repo-RepoAbstract.md)
* This class implements: [Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)




Properties
----------


### $sentry

```
protected mixed $sentry
```





* Visibility: **protected**


Methods
-------


### \Sentinel\Repo\User\SentryUser::__construct()

```
mixed Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::__construct()(\Cartalyst\Sentry\Sentry $sentry)
```

Construct a new SentryUser Object



* Visibility: **public**

#### Arguments

* $sentry **Cartalyst\Sentry\Sentry**



### \Sentinel\Repo\User\SentryUser::store()

```
\Sentinel\Repo\User\Response Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::store()($data)
```

Store a newly created resource in storage.



* Visibility: **public**

#### Arguments

* $data **mixed**



### \Sentinel\Repo\User\SentryUser::update()

```
\Sentinel\Repo\User\Response Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::update()(array $data)
```

Update the specified resource in storage.



* Visibility: **public**

#### Arguments

* $data **array**



### \Sentinel\Repo\User\SentryUser::destroy()

```
\Sentinel\Repo\User\Response Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::destroy()(int $id)
```

Remove the specified resource from storage.



* Visibility: **public**

#### Arguments

* $id **int**



### \Sentinel\Repo\User\SentryUser::activate()

```
bool Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::activate()(int $id, string $code)
```

Attempt activation for the specified user



* Visibility: **public**

#### Arguments

* $id **int**
* $code **string**



### \Sentinel\Repo\User\SentryUser::resend()

```
\Sentinel\Repo\User\Response Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::resend()(Array $data)
```

Resend the activation email to the specified email address



* Visibility: **public**

#### Arguments

* $data **Array**



### \Sentinel\Repo\User\SentryUser::forgotPassword()

```
Bool Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::forgotPassword()(Array $data)
```

Handle a password reset rewuest



* Visibility: **public**

#### Arguments

* $data **Array**



### \Sentinel\Repo\User\SentryUser::resetPassword()

```
Array Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::resetPassword()(int $id, string $code)
```

Process the password reset request



* Visibility: **public**

#### Arguments

* $id **int**
* $code **string**



### \Sentinel\Repo\User\SentryUser::changePassword()

```
Array Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::changePassword()($data)
```

Process a change password request.



* Visibility: **public**

#### Arguments

* $data **mixed**



### \Sentinel\Repo\User\SentryUser::suspend()

```
Array Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::suspend()(int $id, int $minutes)
```

Suspend a user



* Visibility: **public**

#### Arguments

* $id **int**
* $minutes **int**



### \Sentinel\Repo\User\SentryUser::unSuspend()

```
\Sentinel\Repo\User\[type] Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::unSuspend()(\Sentinel\Repo\User\[type] $id)
```

Remove a users' suspension.



* Visibility: **public**

#### Arguments

* $id **Sentinel\Repo\User\[type]** - &lt;p&gt;[description]&lt;/p&gt;



### \Sentinel\Repo\User\SentryUser::ban()

```
Array Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::ban()(int $id)
```

Ban a user



* Visibility: **public**

#### Arguments

* $id **int**



### \Sentinel\Repo\User\SentryUser::unBan()

```
Array Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::unBan()(int $id)
```

Remove a users' ban



* Visibility: **public**

#### Arguments

* $id **int**



### \Sentinel\Repo\User\SentryUser::byId()

```
\Sentinel\Repo\User\User Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::byId()(integer $id)
```

Return a specific user from the given id



* Visibility: **public**

#### Arguments

* $id **integer**



### \Sentinel\Repo\User\SentryUser::all()

```
\Sentinel\Repo\User\stdObject Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::all()()
```

Return all the registered users



* Visibility: **public**



### \Sentinel\Repo\User\SentryUser::_generatePassword()

```
mixed Sentinel\Repo\User\SentryUser::\Sentinel\Repo\User\SentryUser::_generatePassword()($length, $strength)
```

Generate password - helper function
From http://www.phpscribble.com/i4xzZu/Generate-random-passwords-of-given-length-and-strength



* Visibility: **private**

#### Arguments

* $length **mixed**
* $strength **mixed**



### \Sentinel\Repo\User\UserInterface::store()

```
\Sentinel\Repo\User\Response Sentinel\Repo\User\UserInterface::\Sentinel\Repo\User\UserInterface::store()($data)
```

Store a newly created resource in storage.



* Visibility: **public**
* This method is defined by [Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)

#### Arguments

* $data **mixed**



### \Sentinel\Repo\User\UserInterface::update()

```
\Sentinel\Repo\User\Response Sentinel\Repo\User\UserInterface::\Sentinel\Repo\User\UserInterface::update()(int $id)
```

Update the specified resource in storage.



* Visibility: **public**
* This method is defined by [Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)

#### Arguments

* $id **int**



### \Sentinel\Repo\User\UserInterface::destroy()

```
\Sentinel\Repo\User\Response Sentinel\Repo\User\UserInterface::\Sentinel\Repo\User\UserInterface::destroy()(int $id)
```

Remove the specified resource from storage.



* Visibility: **public**
* This method is defined by [Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)

#### Arguments

* $id **int**



### \Sentinel\Repo\User\UserInterface::byId()

```
\Sentinel\Repo\User\User Sentinel\Repo\User\UserInterface::\Sentinel\Repo\User\UserInterface::byId()(integer $id)
```

Return a specific user from the given id



* Visibility: **public**
* This method is defined by [Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)

#### Arguments

* $id **integer**



### \Sentinel\Repo\User\UserInterface::all()

```
\Sentinel\Repo\User\stdObject Sentinel\Repo\User\UserInterface::\Sentinel\Repo\User\UserInterface::all()()
```

Return all the registered users



* Visibility: **public**
* This method is defined by [Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)


