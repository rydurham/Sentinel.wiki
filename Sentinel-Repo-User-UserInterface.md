Sentinel\Repo\User\UserInterface
===============






* Interface name: UserInterface
* Namespace: Sentinel\Repo\User
* This is an **interface**






Methods
-------


### \Sentinel\Repo\User\UserInterface::store()

```
\Sentinel\Repo\User\Response Sentinel\Repo\User\UserInterface::\Sentinel\Repo\User\UserInterface::store()($data)
```

Store a newly created resource in storage.



* Visibility: **public**

#### Arguments

* $data **mixed**



### \Sentinel\Repo\User\UserInterface::update()

```
\Sentinel\Repo\User\Response Sentinel\Repo\User\UserInterface::\Sentinel\Repo\User\UserInterface::update()(int $id)
```

Update the specified resource in storage.



* Visibility: **public**

#### Arguments

* $id **int**



### \Sentinel\Repo\User\UserInterface::destroy()

```
\Sentinel\Repo\User\Response Sentinel\Repo\User\UserInterface::\Sentinel\Repo\User\UserInterface::destroy()(int $id)
```

Remove the specified resource from storage.



* Visibility: **public**

#### Arguments

* $id **int**



### \Sentinel\Repo\User\UserInterface::byId()

```
\Sentinel\Repo\User\User Sentinel\Repo\User\UserInterface::\Sentinel\Repo\User\UserInterface::byId()(integer $id)
```

Return a specific user from the given id



* Visibility: **public**

#### Arguments

* $id **integer**



### \Sentinel\Repo\User\UserInterface::all()

```
\Sentinel\Repo\User\stdObject Sentinel\Repo\User\UserInterface::\Sentinel\Repo\User\UserInterface::all()()
```

Return all the registered users



* Visibility: **public**


