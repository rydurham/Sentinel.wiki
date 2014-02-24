Sentinel\Repo\Group\GroupInterface
===============






* Interface name: GroupInterface
* Namespace: Sentinel\Repo\Group
* This is an **interface**






Methods
-------


### \Sentinel\Repo\Group\GroupInterface::store()

```
\Sentinel\Repo\Group\Response Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::store()($data)
```

Store a newly created resource in storage.



* Visibility: **public**

#### Arguments

* $data **mixed**



### \Sentinel\Repo\Group\GroupInterface::update()

```
\Sentinel\Repo\Group\Response Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::update()(int $id)
```

Update the specified resource in storage.



* Visibility: **public**

#### Arguments

* $id **int**



### \Sentinel\Repo\Group\GroupInterface::destroy()

```
\Sentinel\Repo\Group\Response Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::destroy()(int $id)
```

Remove the specified resource from storage.



* Visibility: **public**

#### Arguments

* $id **int**



### \Sentinel\Repo\Group\GroupInterface::byId()

```
\Sentinel\Repo\Group\User Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::byId()(integer $id)
```

Return a specific user by a given id



* Visibility: **public**

#### Arguments

* $id **integer**



### \Sentinel\Repo\Group\GroupInterface::byName()

```
\Sentinel\Repo\Group\User Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::byName()(string $name)
```

Return a specific user by a given name



* Visibility: **public**

#### Arguments

* $name **string**



### \Sentinel\Repo\Group\GroupInterface::all()

```
\Sentinel\Repo\Group\stdObject Sentinel\Repo\Group\GroupInterface::\Sentinel\Repo\Group\GroupInterface::all()()
```

Return all the registered users



* Visibility: **public**


