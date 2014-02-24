Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm
===============






* Class name: ForgotPasswordForm
* Namespace: Sentinel\Service\Form\ForgotPassword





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


### \Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::__construct()

```
mixed Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::\Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::__construct()(\Sentinel\Service\Validation\ValidableInterface $validator, \Sentinel\Repo\User\UserInterface $user)
```





* Visibility: **public**

#### Arguments

* $validator **[Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)**
* $user **[Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)**



### \Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::forgot()

```
integer Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::\Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::forgot()(array $input)
```

Create a new user



* Visibility: **public**

#### Arguments

* $input **array**



### \Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::errors()

```
array Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::\Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::errors()()
```

Return any validation errors



* Visibility: **public**



### \Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::valid()

```
boolean Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::\Sentinel\Service\Form\ForgotPassword\ForgotPasswordForm::valid()(array $input)
```

Test if form validator passes



* Visibility: **protected**

#### Arguments

* $input **array**


