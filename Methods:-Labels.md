# “Labels” methods and examples

## Get all labels
Method:
```php
getAllLabels();
```

Example:
```php
$allLabels = $Todoist->getAllLabels();
print_r($allLabels);

Array
(
    [0] => stdClass Object
        (
            [id] => 2148896065
            [name] => Urgent
            [order] => 1
        )

    [1] => stdClass Object
        (
            [id] => 2148896066
            [name] => Someday
            [order] => 2
        )
)
```

---

## Create a new label
Method:
```php
createLabel($name);
```

Example:
```php
$createLabel = $Todoist->createLabel('Example Label');
print_r($createLabel);

stdClass Object
(
    [id] => 2148896073
    [name] => Example_Label
    [order] => 3
)
```

---

## Get a label
Method:
```php
getLabel($labelId);
```

Example:
```php
$label = $Todoist->getLabel('2148896073');
print_r($label);

stdClass Object
(
    [id] => 2148896073
    [name] => Example_Label
    [order] => 3
)
```

---

## Update _(actually rename…)_ a label
Method:
```php
updateLabel($labelId, $name); // also renameLabel($labelId, $name);
```

Example:
```php
$success = $Todoist->updateLabel('2148896073', 'New Label Name');
print_r($success);

1
```

---

## Delete a label
Method:
```php
deleteLabel($labelId);
```

Example:
```php
$success = $Todoist->deleteLabel($2148896073);
print_r($success);

1
```