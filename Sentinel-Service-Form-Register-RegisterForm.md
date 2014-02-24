Sentinel\Service\Form\Register\RegisterForm
===============






* Class name: RegisterForm
* Namespace: Sentinel\Service\Form\Register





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


### \Sentinel\Service\Form\Register\RegisterForm::__construct()

```
mixed Sentinel\Service\Form\Register\RegisterForm::\Sentinel\Service\Form\Register\RegisterForm::__construct()(\Sentinel\Service\Validation\ValidableInterface $validator, \Sentinel\Repo\User\UserInterface $user)
```





* Visibility: **public**

#### Arguments

* $validator **[Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)**
* $user **[Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)**



### \Sentinel\Service\Form\Register\RegisterForm::save()

```
integer Sentinel\Service\Form\Register\RegisterForm::\Sentinel\Service\Form\Register\RegisterForm::save()(array $input)
```

Create a new user



* Visibility: **public**

#### Arguments

* $input **array**



### \Sentinel\Service\Form\Register\RegisterForm::errors()

```
array Sentinel\Service\Form\Register\RegisterForm::\Sentinel\Service\Form\Register\RegisterForm::errors()()
```

Return any validation errors



* Visibility: **public**



### \Sentinel\Service\Form\Register\RegisterForm::valid()

```
boolean Sentinel\Service\Form\Register\RegisterForm::\Sentinel\Service\Form\Register\RegisterForm::valid()(array $input)
```

Test if form validator passes



* Visibility: **protected**

#### Arguments

* $input **array**


