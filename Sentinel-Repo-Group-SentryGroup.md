Sentinel\Repo\Group\SentryGroup
===============






* Class name: SentryGroup
* Namespace: Sentinel\Repo\Group
* Parent class: [Sentinel\Repo\RepoAbstract](Sentinel-Repo-RepoAbstract.md)
* This class implements: [Sentinel\Repo\Group\GroupInterface](Sentinel-Repo-Group-GroupInterface.md)




Properties
----------


### $sentry

```
protected mixed $sentry
```





* Visibility: **protected**


Methods
-------


### \Sentinel\Repo\Group\SentryGroup::__construct()

```
mixed Sentinel\Repo\Group\SentryGroup::\Sentinel\Repo\Group\SentryGroup::__construct()(\Cartalyst\Sentry\Sentry $sentry)
```

Construct a new SentryGroup Object



* Visibility: **public**

#### Arguments

* $sentry **Cartalyst\Sentry\Sentry**



### \Sentinel\Repo\Group\SentryGroup::store()

```
\Sentinel\Repo\Group\Response Sentinel\Repo\Group\SentryGroup::\Sentinel\Repo\Group\SentryGroup::store()($data)
```

Store a newly created resource in storage.



* Visibility: **public**

#### Arguments

* $data **mixed**



### \Sentinel\Repo\Group\SentryGroup::update()

```
\Sentinel\Repo\Group\Response Sentinel\Repo\Group\SentryGroup::\Sentinel\Repo\Group\SentryGroup::update()($data)
```

Update the specified resource in storage.



* Visibility: **public**

#### Arguments

* $data **mixed**



### \Sentinel\Repo\Group\SentryGroup::destroy()

```
\Sentinel\Repo\Group\Response Sentinel\Repo\Group\SentryGroup::\Sentinel\Repo\Group\SentryGroup::destroy()(int $id)
```

Remove the specified resource from storage.



* Visibility: **public**

#### Arguments

* $id **int**



### \Sentinel\Repo\Group\SentryGroup::byId()

```
\Sentinel\Repo\Group\Group Sentinel\Repo\Group\SentryGroup::\Sentinel\Repo\Group\SentryGroup::byId()(integer $id)
```

Return a specific group by a given id



* Visibility: **public**

#### Arguments

* $id **integer**



### \Sentinel\Repo\Group\SentryGroup::byName()

```
\Sentinel\Repo\Group\Group Sentinel\Repo\Group\SentryGroup::\Sentinel\Repo\Group\SentryGroup::byName()(string $name)
```

Return a specific group by a given name



* Visibility: **public**

#### Arguments

* $name **string**



### \Sentinel\Repo\Group\SentryGroup::all()

```
\Sentinel\Repo\Group\stdObject Sentinel\Repo\Group\SentryGroup::\Sentinel\Repo\Group\SentryGroup::all()()
```

Return all the registered groups



* Visibility: **public**



### \Sentinel\Repo\Group\GroupInterface::store()

```
\Sentinel\Repo\Group\Response Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::store()($data)
```

Store a newly created resource in storage.



* Visibility: **public**
* This method is defined by [Sentinel\Repo\Group\GroupInterface](Sentinel-Repo-Group-GroupInterface.md)

#### Arguments

* $data **mixed**



### \Sentinel\Repo\Group\GroupInterface::update()

```
\Sentinel\Repo\Group\Response Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::update()(int $id)
```

Update the specified resource in storage.



* Visibility: **public**
* This method is defined by [Sentinel\Repo\Group\GroupInterface](Sentinel-Repo-Group-GroupInterface.md)

#### Arguments

* $id **int**



### \Sentinel\Repo\Group\GroupInterface::destroy()

```
\Sentinel\Repo\Group\Response Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::destroy()(int $id)
```

Remove the specified resource from storage.



* Visibility: **public**
* This method is defined by [Sentinel\Repo\Group\GroupInterface](Sentinel-Repo-Group-GroupInterface.md)

#### Arguments

* $id **int**



### \Sentinel\Repo\Group\GroupInterface::byId()

```
\Sentinel\Repo\Group\User Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::byId()(integer $id)
```

Return a specific user by a given id



* Visibility: **public**
* This method is defined by [Sentinel\Repo\Group\GroupInterface](Sentinel-Repo-Group-GroupInterface.md)

#### Arguments

* $id **integer**



### \Sentinel\Repo\Group\GroupInterface::byName()

```
\Sentinel\Repo\Group\User Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::byName()(string $name)
```

Return a specific user by a given name



* Visibility: **public**
* This method is defined by [Sentinel\Repo\Group\GroupInterface](Sentinel-Repo-Group-GroupInterface.md)

#### Arguments

* $name **string**



### \Sentinel\Repo\Group\GroupInterface::all()

```
\Sentinel\Repo\Group\stdObject Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::all()()
```

Return all the registered users



* Visibility: **public**
* This method is defined by [Sentinel\Repo\Group\GroupInterface](Sentinel-Repo-Group-GroupInterface.md)


