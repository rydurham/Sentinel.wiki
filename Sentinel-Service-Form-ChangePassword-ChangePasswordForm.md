Sentinel\Service\Form\ChangePassword\ChangePasswordForm
===============






* Class name: ChangePasswordForm
* Namespace: Sentinel\Service\Form\ChangePassword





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


### \Sentinel\Service\Form\ChangePassword\ChangePasswordForm::__construct()

```
mixed Sentinel\Service\Form\ChangePassword\ChangePasswordForm::\Sentinel\Service\Form\ChangePassword\ChangePasswordForm::__construct()(\Sentinel\Service\Validation\ValidableInterface $validator, \Sentinel\Repo\User\UserInterface $user)
```





* Visibility: **public**

#### Arguments

* $validator **[Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)**
* $user **[Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)**



### \Sentinel\Service\Form\ChangePassword\ChangePasswordForm::change()

```
integer Sentinel\Service\Form\ChangePassword\ChangePasswordForm::\Sentinel\Service\Form\ChangePassword\ChangePasswordForm::change()(array $input)
```

Create a new user



* Visibility: **public**

#### Arguments

* $input **array**



### \Sentinel\Service\Form\ChangePassword\ChangePasswordForm::errors()

```
array Sentinel\Service\Form\ChangePassword\ChangePasswordForm::\Sentinel\Service\Form\ChangePassword\ChangePasswordForm::errors()()
```

Return any validation errors



* Visibility: **public**



### \Sentinel\Service\Form\ChangePassword\ChangePasswordForm::valid()

```
boolean Sentinel\Service\Form\ChangePassword\ChangePasswordForm::\Sentinel\Service\Form\ChangePassword\ChangePasswordForm::valid()(array $input)
```

Test if form validator passes



* Visibility: **protected**

#### Arguments

* $input **array**


