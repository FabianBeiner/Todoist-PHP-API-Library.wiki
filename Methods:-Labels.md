# “Labels” methods and examples

## Get all labels
```php
$allLabels = $Todoist->getAllLabels();
```

Example result:
```
print_r($allLabels);

(
    [0] => stdClass Object
        (
            [id] => 12121212
            [name] => LabelName
            [order] => 1
        )

    [1] => stdClass Object
        (
            [id] => 34343434
            [name] => Another_Label
            [order] => 2
        )

    …
)
```

---

## Create a new label
```php
$createLabel = $Todoist->createLabel('Example Label');
```

Example result:
```
print_r($createLabel);

stdClass Object
(
    [id] => 555888999
    [name] => Example_Label
    [order] => 3
)
```

---

## Get a label
```php
$label = $Todoist->getLabel('555888999');
```

Example result:
```
print_r($project);print_r($label);

stdClass Object
(
    [id] => 555888999
    [name] => Example_Label
    [order] => 3
)
```

---

## Update _(actually rename…)_ a label
```php
$Todoist->updateProject('555888999', 'New Label Name');
```

Example result:
```
print_r($Todoist->renameLabel('555888999', 'New Label Name'));

1
```

---

## Delete a label
```php
$Todoist->deleteLabel('555888999');
```

Example result:
```
print_r($Todoist->deleteLabel('555888999'));

1
```