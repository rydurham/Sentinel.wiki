Sentinel\Service\Form\User\UserForm
===============






* Class name: UserForm
* Namespace: Sentinel\Service\Form\User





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


### \Sentinel\Service\Form\User\UserForm::__construct()

```
mixed Sentinel\Service\Form\User\UserForm::\Sentinel\Service\Form\User\UserForm::__construct()(\Sentinel\Service\Validation\ValidableInterface $validator, \Sentinel\Repo\User\UserInterface $user)
```





* Visibility: **public**

#### Arguments

* $validator **[Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)**
* $user **[Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)**



### \Sentinel\Service\Form\User\UserForm::update()

```
integer Sentinel\Service\Form\User\UserForm::\Sentinel\Service\Form\User\UserForm::update()(array $input)
```

Create a new user



* Visibility: **public**

#### Arguments

* $input **array**



### \Sentinel\Service\Form\User\UserForm::errors()

```
array Sentinel\Service\Form\User\UserForm::\Sentinel\Service\Form\User\UserForm::errors()()
```

Return any validation errors



* Visibility: **public**



### \Sentinel\Service\Form\User\UserForm::valid()

```
boolean Sentinel\Service\Form\User\UserForm::\Sentinel\Service\Form\User\UserForm::valid()(array $input)
```

Test if form validator passes



* Visibility: **protected**

#### Arguments

* $input **array**


