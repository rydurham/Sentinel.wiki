Sentinel\Service\Form\ResendActivation\ResendActivationForm
===============






* Class name: ResendActivationForm
* Namespace: Sentinel\Service\Form\ResendActivation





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


### \Sentinel\Service\Form\ResendActivation\ResendActivationForm::__construct()

```
mixed Sentinel\Service\Form\ResendActivation\ResendActivationForm::\Sentinel\Service\Form\ResendActivation\ResendActivationForm::__construct()(\Sentinel\Service\Validation\ValidableInterface $validator, \Sentinel\Repo\User\UserInterface $user)
```





* Visibility: **public**

#### Arguments

* $validator **[Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)**
* $user **[Sentinel\Repo\User\UserInterface](Sentinel-Repo-User-UserInterface.md)**



### \Sentinel\Service\Form\ResendActivation\ResendActivationForm::resend()

```
integer Sentinel\Service\Form\ResendActivation\ResendActivationForm::\Sentinel\Service\Form\ResendActivation\ResendActivationForm::resend()(array $input)
```

Create a new user



* Visibility: **public**

#### Arguments

* $input **array**



### \Sentinel\Service\Form\ResendActivation\ResendActivationForm::errors()

```
array Sentinel\Service\Form\ResendActivation\ResendActivationForm::\Sentinel\Service\Form\ResendActivation\ResendActivationForm::errors()()
```

Return any validation errors



* Visibility: **public**



### \Sentinel\Service\Form\ResendActivation\ResendActivationForm::valid()

```
boolean Sentinel\Service\Form\ResendActivation\ResendActivationForm::\Sentinel\Service\Form\ResendActivation\ResendActivationForm::valid()(array $input)
```

Test if form validator passes



* Visibility: **protected**

#### Arguments

* $input **array**


