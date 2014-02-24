Sentinel\Service\Form\SuspendUser\SuspendUserForm
===============






* Class name: SuspendUserForm
* Namespace: Sentinel\Service\Form\SuspendUser





Properties
----------


### $data

```
protected array $data
```

Form Data



* Visibility: **protected**


### $validator

```
protected \Cesario\Service\Form\ValidableInterface $validator
```

Validator



* Visibility: **protected**


### $user

```
protected \Cesario\Repo\Session\SessionInterface $user
```

Session Repository



* Visibility: **protected**


Methods
-------


### \Sentinel\Service\Form\SuspendUser\SuspendUserForm::__construct()

```
mixed Sentinel\Service\Form\SuspendUser\SuspendUserForm::\Sentinel\Service\Form\SuspendUser\SuspendUserForm::__construct()(\Sentinel\Service\Validation\ValidableInterface $validator, \Sentinel\Repo\User\UserInterface $user)
```





* Visibility: **public**

#### Arguments

* $validator **[Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)**
* $user **[Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)**



### \Sentinel\Service\Form\SuspendUser\SuspendUserForm::suspend()

```
integer Sentinel\Service\Form\SuspendUser\SuspendUserForm::\Sentinel\Service\Form\SuspendUser\SuspendUserForm::suspend()(array $input)
```

Process the requested action



* Visibility: **public**

#### Arguments

* $input **array**



### \Sentinel\Service\Form\SuspendUser\SuspendUserForm::errors()

```
array Sentinel\Service\Form\SuspendUser\SuspendUserForm::\Sentinel\Service\Form\SuspendUser\SuspendUserForm::errors()()
```

Return any validation errors



* Visibility: **public**



### \Sentinel\Service\Form\SuspendUser\SuspendUserForm::valid()

```
boolean Sentinel\Service\Form\SuspendUser\SuspendUserForm::\Sentinel\Service\Form\SuspendUser\SuspendUserForm::valid()(array $input)
```

Test if form validator passes



* Visibility: **protected**

#### Arguments

* $input **array**


