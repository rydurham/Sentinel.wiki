Sentinel\Service\Form\Login\LoginForm
===============






* Class name: LoginForm
* Namespace: Sentinel\Service\Form\Login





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


### $session

```
protected \Cesario\Repo\Session\SessionInterface $session
```

Session Repository



* Visibility: **protected**


Methods
-------


### \Sentinel\Service\Form\Login\LoginForm::__construct()

```
mixed Sentinel\Service\Form\Login\LoginForm::\Sentinel\Service\Form\Login\LoginForm::__construct()(\Sentinel\Service\Validation\ValidableInterface $validator, \Sentinel\Repo\Session\SessionInterface $session)
```





* Visibility: **public**

#### Arguments

* $validator **[Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)**
* $session **[Sentinel\Repo\Session\SessionInterface](Sentinel-Repo-Session-SessionInterface.md)**



### \Sentinel\Service\Form\Login\LoginForm::save()

```
integer Sentinel\Service\Form\Login\LoginForm::\Sentinel\Service\Form\Login\LoginForm::save()(array $input)
```

Create a new session



* Visibility: **public**

#### Arguments

* $input **array**



### \Sentinel\Service\Form\Login\LoginForm::errors()

```
array Sentinel\Service\Form\Login\LoginForm::\Sentinel\Service\Form\Login\LoginForm::errors()()
```

Return any validation errors



* Visibility: **public**



### \Sentinel\Service\Form\Login\LoginForm::valid()

```
boolean Sentinel\Service\Form\Login\LoginForm::\Sentinel\Service\Form\Login\LoginForm::valid()(array $input)
```

Test if form validator passes



* Visibility: **protected**

#### Arguments

* $input **array**


