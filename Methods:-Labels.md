# “Labels” methods and examples

> **Version 3.x (Todoist API v1):** Label IDs are strings, `order_key` is new, and update methods accept an optional parameter array. See the [migration guide](https://github.com/FabianBeiner/Todoist-PHP-API-Library/blob/main/docs/MIGRATION-3.0.md).

**Labels are a Premium feature by Todoist.**

## Validation

- Invalid label IDs return `false` without sending a request.
- Empty or whitespace-only label names and shared-label names return `false` without sending a request.

## Get all labels

Method:
```php
getAllLabels();
```

Example:
```php
$labels = $Todoist->getAllLabels();

// All pages are returned as a flat array. IDs are strings.
// [
//   [
//     'id' => '2148896065',
//     'name' => 'Tomorrow',
//     'order' => 1,
//     'order_key' => '...',
//     'is_favorite' => false,
//     ...
//   ],
// ]
```

---

## Create a new label

Method:
```php
createLabel(string $labelName, array $optionalParameters = []);
```

Example:
```php
$label = $Todoist->createLabel('Another Label');
// ['id' => '2153820097', 'name' => 'Another_Label', 'order' => 26, ...]
```

Optional parameters are passed through: `order`, `color`, `is_favorite`, and other API v1 fields.

---

## Get a label

Method:
```php
getLabel(string $labelId);
```

Example:
```php
$label = $Todoist->getLabel('2153820097');
// ['id' => '2153820097', 'name' => 'Another_Label', 'order' => 26, ...]
```

---

## Update a label

Method:
```php
updateLabel(string $labelId, array $optionalParameters = []);
```

Example:
```php
$label = $Todoist->updateLabel('2153820097', [
    'name' => 'New Name Label',
    'color' => 'red',
]);
// Returns the updated label array.
```

---

## Delete a label

Method:
```php
deleteLabel(string $labelId);
```

Example:
```php
$success = $Todoist->deleteLabel('2153820097');
// true on success; throws TodoistException on an HTTP error.
```

---

## Shared labels

Methods:
```php
getAllSharedLabels();
renameSharedLabels(string $sharedLabelName, string $newSharedLabelName);
removeSharedLabels(string $sharedLabelName);
```

Examples:
```php
$shared = $Todoist->getAllSharedLabels(); // flat array of label-name strings

$Todoist->renameSharedLabels('old-name', 'new-name'); // POST body: name, new_name
$Todoist->removeSharedLabels('new-name'); // POST body: name
```
