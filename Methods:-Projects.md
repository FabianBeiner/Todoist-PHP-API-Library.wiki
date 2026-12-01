# “Projects” methods and examples

> **Version 3.x (Todoist API v1):** Project IDs are strings, `order` is now `child_order`, and `comment_count`/`url` are gone. See the [migration guide](https://github.com/FabianBeiner/Todoist-PHP-API-Library/blob/main/docs/MIGRATION-3.0.md).

## Validation

- Invalid project IDs return `false` without sending a request.
- Empty or whitespace-only project names return `false` without sending a request.

## Get all projects

Method:
```php
getAllProjects();
```

Example:
```php
$projects = $Todoist->getAllProjects();

// All pages are returned as a flat array. IDs are strings.
// [
//   [
//     'id' => '2168427835',
//     'name' => 'Inbox',
//     'inbox_project' => true,
//     'child_order' => 0,
//     ...
//   ],
// ]
```

## Create a new project

Method:
```php
createProject(string $projectName, array $optionalParameters = []);
```

Example:
```php
$project = $Todoist->createProject('Example Project');
// ['id' => '2225813386', 'name' => 'Example Project', 'child_order' => 5, ...]

$child = $Todoist->createProject('Child Project', ['parent_id' => '2225813386']);
// JSON body: ['name' => 'Child Project', 'parent_id' => '2225813386']
```

Optional parameters are passed through to the API v1 create-project body. See the [API v1 documentation](https://developer.todoist.com/api/v1/) for `description`, `color`, `icon`, `is_favorite`, `view_style`, and `workspace_id`.

---

## Get a project

Method:
```php
getProject(string $projectId);
```

Example:
```php
$project = $Todoist->getProject('2225813386');
// ['id' => '2225813386', 'name' => 'Example Project', 'child_order' => 5, ...]
```

The response is a personal or workspace project, as returned by API v1.

---

## Update a project

Method:
```php
updateProject(string $projectId, array $optionalParameters = []);
```

Example:
```php
$project = $Todoist->updateProject('2225813386', ['name' => 'Example Project Renamed']);
// Returns the updated project array.
```

Optional parameters are passed through. The API v1 update body accepts `name`, `description`, `color`, `icon`, `is_favorite`, `view_style`, `child_order`, `is_collapsed`, and `folder_id`.

---

## Delete a project

Method:
```php
deleteProject(string $projectId);
```

Example:
```php
$success = $Todoist->deleteProject('2225813386');
// true on success; throws TodoistException on an HTTP error.
```

---

## Get all collaborators

Method:
```php
getAllCollaborators(string $projectId);
```

Example:
```php
$collaborators = $Todoist->getAllCollaborators('2225813386');
// [['id' => '...', 'name' => '...', 'email' => '...'], ...]
```

Returns all pages as one flat array. An invalid project ID returns `false` without sending a request.
