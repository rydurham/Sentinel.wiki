Sentinel\Service\Form\Group\GroupForm
===============






* Class name: GroupForm
* Namespace: Sentinel\Service\Form\Group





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
protected \Sentinel\Service\Form\ValidableInterface $validator
```

Validator



* Visibility: **protected**


### $group

```
protected \Sentinel\Repo\Group\GroupInterface $group
```

Group Repository



* Visibility: **protected**


Methods
-------


### \Sentinel\Service\Form\Group\GroupForm::__construct()

```
mixed Sentinel\Service\Form\Group\GroupForm::\Sentinel\Service\Form\Group\GroupForm::__construct()(\Sentinel\Service\Validation\ValidableInterface $validator, \Sentinel\Repo\Group\GroupInterface $group)
```





* Visibility: **public**

#### Arguments

* $validator **[Sentinel\Service\Validation\ValidableInterface](Sentinel-Service-Validation-ValidableInterface.md)**
* $group **[Sentinel\Repo\Group\GroupInterface](Sentinel-Repo-Group-GroupInterface.md)**



### \Sentinel\Service\Form\Group\GroupForm::save()

```
integer Sentinel\Service\Form\Group\GroupForm::\Sentinel\Service\Form\Group\GroupForm::save()(array $input)
```

Create a new group



* Visibility: **public**

#### Arguments

* $input **array**



### \Sentinel\Service\Form\Group\GroupForm::update()

```
integer Sentinel\Service\Form\Group\GroupForm::\Sentinel\Service\Form\Group\GroupForm::update()(array $input)
```

Update new group



* Visibility: **public**

#### Arguments

* $input **array**



### \Sentinel\Service\Form\Group\GroupForm::errors()

```
array Sentinel\Service\Form\Group\GroupForm::\Sentinel\Service\Form\Group\GroupForm::errors()()
```

Return any validation errors



* Visibility: **public**



### \Sentinel\Service\Form\Group\GroupForm::valid()

```
boolean Sentinel\Service\Form\Group\GroupForm::\Sentinel\Service\Form\Group\GroupForm::valid()(array $input)
```

Test if form validator passes



* Visibility: **protected**

#### Arguments

* $input **array**


