Sentinel\Repo\Session\SentrySession
===============






* Class name: SentrySession
* Namespace: Sentinel\Repo\Session
* Parent class: [Sentinel\Repo\RepoAbstract](Sentinel-Repo-RepoAbstract.md)
* This class implements: [Sentinel\Repo\Session\SessionInterface](Sentinel-Repo-Session-SessionInterface.md)




Properties
----------


### $sentry

```
protected mixed $sentry
```





* Visibility: **protected**


### $throttleProvider

```
protected mixed $throttleProvider
```





* Visibility: **protected**


Methods
-------


### \Sentinel\Repo\Session\SentrySession::__construct()

```
mixed Sentinel\Repo\Session\SentrySession::\Sentinel\Repo\Session\SentrySession::__construct()(\Cartalyst\Sentry\Sentry $sentry)
```





* Visibility: **public**

#### Arguments

* $sentry **Cartalyst\Sentry\Sentry**



### \Sentinel\Repo\Session\SentrySession::store()

```
\Sentinel\Repo\Session\Response Sentinel\Repo\Session\SentrySession::\Sentinel\Repo\Session\SentrySession::store()($data)
```

Store a newly created resource in storage.



* Visibility: **public**

#### Arguments

* $data **mixed**



### \Sentinel\Repo\Session\SentrySession::destroy()

```
\Sentinel\Repo\Session\Response Sentinel\Repo\Session\SentrySession::\Sentinel\Repo\Session\SentrySession::destroy()()
```

Remove the specified resource from storage.



* Visibility: **public**



### \Sentinel\Repo\Session\SessionInterface::store()

```
\Sentinel\Repo\Session\Response Sentinel\Repo\Session\SessionInterface::\Sentinel\Repo\Session\SessionInterface::store()($data)
```

Store a newly created resource in storage.



* Visibility: **public**
* This method is defined by [Sentinel\Repo\Session\SessionInterface](Sentinel-Repo-Session-SessionInterface.md)

#### Arguments

* $data **mixed**



### \Sentinel\Repo\Session\SessionInterface::destroy()

```
\Sentinel\Repo\Session\Response Sentinel\Repo\Session\SessionInterface::\Sentinel\Repo\Session\SessionInterface::destroy()()
```

Remove the specified resource from storage.



* Visibility: **public**
* This method is defined by [Sentinel\Repo\Session\SessionInterface](Sentinel-Repo-Session-SessionInterface.md)


