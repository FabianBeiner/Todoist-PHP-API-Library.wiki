# Sections

> **Version 3.0 (Todoist API v1):** Section IDs are strings, `order` is now `section_order`, and `updateSection` accepts an optional parameter array. See the [migration guide](https://github.com/FabianBeiner/Todoist-PHP-API-Library/blob/main/docs/MIGRATION-3.0.md).

The method list is on the [Home](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Home) page.

## Methods

```php
getAllSections(?string $projectId = null);
createSection(string $sectionName, string $projectId, array $optionalParameters = []);
getSection(string $sectionId);
updateSection(string $sectionId, string $newSectionName, array $optionalParameters = []);
deleteSection(string $sectionId);
```

## Notes

- `getAllSections()` returns a flat array of all pages. Pass a project ID to filter; `null` or an empty string returns all sections.
- `createSection` passes optional parameters through; `name` and `project_id` win.
- `updateSection` example:

```php
$Todoist->updateSection('1234567890', 'New name', [
    'section_order' => 2,
    'description' => 'Updated description',
]);
```

- The API v1 section field `section_order` replaces REST v2’s `order`.
