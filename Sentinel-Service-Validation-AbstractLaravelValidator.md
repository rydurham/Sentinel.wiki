Sentinel\Service\Validation\AbstractLaravelValidator
===============






* Class name: AbstractLaravelValidator
* Namespace: Sentinel\Service\Validation
* This is an **abstract** class
* This class implements: [Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)




Properties
----------


### $validator

```
protected \Illuminate\Validation\Factory $validator
```

Validator



* Visibility: **protected**


### $data

```
protected Array $data = array()
```

Validation data key => value array



* Visibility: **protected**


### $errors

```
protected Array $errors = array()
```

Validation errors



* Visibility: **protected**


### $rules

```
protected Array $rules = array()
```

Validation rules



* Visibility: **protected**


### $messages

```
protected Array $messages = array()
```

Custom Validation Messages



* Visibility: **protected**


Methods
-------


### \Sentinel\Service\Validation\AbstractLaravelValidator::__construct()

```
mixed Sentinel\Service\Validation\AbstractLaravelValidator::\Sentinel\Service\Validation\AbstractLaravelValidator::__construct()(\Illuminate\Validation\Factory $validator)
```





* Visibility: **public**

#### Arguments

* $validator **Illuminate\Validation\Factory**



### \Sentinel\Service\Validation\AbstractLaravelValidator::with()

```
\Sentinel\Service\Validation\AbstractLaravelValidator Sentinel\Service\Validation\AbstractLaravelValidator::\Sentinel\Service\Validation\AbstractLaravelValidator::with()(array $data)
```

Set data to validate



* Visibility: **public**

#### Arguments

* $data **array**



### \Sentinel\Service\Validation\AbstractLaravelValidator::passes()

```
boolean Sentinel\Service\Validation\AbstractLaravelValidator::\Sentinel\Service\Validation\AbstractLaravelValidator::passes()()
```

Validation passes or fails



* Visibility: **public**



### \Sentinel\Service\Validation\AbstractLaravelValidator::errors()

```
array Sentinel\Service\Validation\AbstractLaravelValidator::\Sentinel\Service\Validation\AbstractLaravelValidator::errors()()
```

Return errors, if any



* Visibility: **public**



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


