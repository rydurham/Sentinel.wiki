Sentinel\Service\Form\ChangePassword\ChangePasswordFormLaravelValidator
===============






* Class name: ChangePasswordFormLaravelValidator
* Namespace: Sentinel\Service\Form\ChangePassword
* Parent class: [Sentinel\Service\Validation\AbstractLaravelValidator](Sentinel-Service-Validation-AbstractLaravelValidator.md)





Properties
----------


### $rules

```
protected Array $rules = array('oldPassword' => 'required|min:6', 'newPassword' => 'required|min:6|confirmed', 'newPassword_confirmation' => 'required')
```

Validation rules



* Visibility: **protected**


### $validator

```
protected \Illuminate\Validation\Factory $validator
```

Validator



* Visibility: **protected**
* This property is defined by [Sentinel\Service\Validation\AbstractLaravelValidator](Sentinel-Service-Validation-AbstractLaravelValidator.md)


### $data

```
protected Array $data = array()
```

Validation data key => value array



* Visibility: **protected**
* This property is defined by [Sentinel\Service\Validation\AbstractLaravelValidator](Sentinel-Service-Validation-AbstractLaravelValidator.md)


### $errors

```
protected Array $errors = array()
```

Validation errors



* Visibility: **protected**
* This property is defined by [Sentinel\Service\Validation\AbstractLaravelValidator](Sentinel-Service-Validation-AbstractLaravelValidator.md)


### $messages

```
protected Array $messages = array()
```

Custom Validation Messages



* Visibility: **protected**
* This property is defined by [Sentinel\Service\Validation\AbstractLaravelValidator](Sentinel-Service-Validation-AbstractLaravelValidator.md)


Methods
-------


### \Sentinel\Service\Validation\AbstractLaravelValidator::__construct()

```
mixed Sentinel\Service\Validation\AbstractLaravelValidator::\Sentinel\Service\Validation\AbstractLaravelValidator::__construct()(\Illuminate\Validation\Factory $validator)
```





* Visibility: **public**
* This method is defined by [Sentinel\Service\Validation\AbstractLaravelValidator](Sentinel-Service-Validation-AbstractLaravelValidator.md)

#### Arguments

* $validator **Illuminate\Validation\Factory**



### \Sentinel\Service\Validation\AbstractLaravelValidator::with()

```
\Sentinel\Service\Validation\AbstractLaravelValidator Sentinel\Service\Validation\AbstractLaravelValidator::\Sentinel\Service\Validation\AbstractLaravelValidator::with()(array $data)
```

Set data to validate



* Visibility: **public**
* This method is defined by [Sentinel\Service\Validation\AbstractLaravelValidator](Sentinel-Service-Validation-AbstractLaravelValidator.md)

#### Arguments

* $data **array**



### \Sentinel\Service\Validation\AbstractLaravelValidator::passes()

```
boolean Sentinel\Service\Validation\AbstractLaravelValidator::\Sentinel\Service\Validation\AbstractLaravelValidator::passes()()
```

Validation passes or fails



* Visibility: **public**
* This method is defined by [Sentinel\Service\Validation\AbstractLaravelValidator](Sentinel-Service-Validation-AbstractLaravelValidator.md)



### \Sentinel\Service\Validation\AbstractLaravelValidator::errors()

```
array Sentinel\Service\Validation\AbstractLaravelValidator::\Sentinel\Service\Validation\AbstractLaravelValidator::errors()()
```

Return errors, if any



* Visibility: **public**
* This method is defined by [Sentinel\Service\Validation\AbstractLaravelValidator](Sentinel-Service-Validation-AbstractLaravelValidator.md)



### \Sentinel\Service\Validation\ValidableInterface::with()

```
\Cesario\Service\Validation\ValidableInterface Sentinel\Service\Validation\ValidableInterface::\Sentinel\Service\Validation\ValidableInterface::with()(array $input)
```

Add data to validate against



* Visibility: **public**
* This method is defined by [Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)

#### Arguments

* $input **array**



### \Sentinel\Service\Validation\ValidableInterface::passes()

```
boolean Sentinel\Service\Validation\ValidableInterface::\Sentinel\Service\Validation\ValidableInterface::passes()()
```

Test if validation passes



* Visibility: **public**
* This method is defined by [Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)



### \Sentinel\Service\Validation\ValidableInterface::errors()

```
array Sentinel\Service\Validation\ValidableInterface::\Sentinel\Service\Validation\ValidableInterface::errors()()
```

Retreive validation errors



* Visibility: **public**
* This method is defined by [Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)


