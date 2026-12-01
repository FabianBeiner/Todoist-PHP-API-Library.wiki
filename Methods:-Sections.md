# Sections

> **Version 3.x (Todoist API v1):** Section IDs are strings, `order` is now `section_order`, and `updateSection` accepts an optional parameter array. See the [migration guide](https://github.com/FabianBeiner/Todoist-PHP-API-Library/blob/main/docs/MIGRATION-3.0.md).

The method list is on the [Home](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Home) page.

## Get all sections

Method:
```php
getAllSections(?string $projectId = null);
```

Examples:
```php
$sections = $Todoist->getAllSections();             // all active sections
$sections = $Todoist->getAllSections('1234567890'); // one project
```

Pass `null` or an empty string for all sections. A non-empty project ID must be URL-safe (`A-Z`, `a-z`, `0-9`, `_`, `-`); invalid IDs return `false` without a request. All pages are returned as one flat array.

---

## Create a new section

Method:
```php
createSection(string $sectionName, string $projectId, array $optionalParameters = []);
```

Example:
```php
$section = $Todoist->createSection('Planning', '1234567890', [
    'description' => 'Sprint planning',
]);
// ['id' => '...', 'name' => 'Planning', 'project_id' => '1234567890', ...]
```

`name` and `project_id` are required and win over the same keys in the optional array. An invalid project ID or an empty or whitespace-only name returns `false` without a request.

---

## Get a single section

Method:
```php
getSection(string $sectionId);
```

Example:
```php
$section = $Todoist->getSection('1234567890');
// ['id' => '1234567890', 'name' => 'Planning', ...]
```

An invalid ID returns `false`; a missing section throws `TodoistException` (404).

---

## Update a section

Method:
```php
updateSection(string $sectionId, string $newSectionName, array $optionalParameters = []);
```

Example:
```php
$section = $Todoist->updateSection('1234567890', 'New name', [
    'section_order' => 2,
    'description' => 'Updated description',
]);
// Returns the updated section array.
```

`newSectionName` is required. Invalid IDs and empty or whitespace-only names return `false`. The API v1 field `section_order` replaces REST v2’s `order`.

---

## Delete a section

Method:
```php
deleteSection(string $sectionId);
```

Example:
```php
$success = $Todoist->deleteSection('1234567890'); // true on success
```

An invalid ID returns `false`; an HTTP error throws `TodoistException`.
