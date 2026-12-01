# Tasks

> **Version 3.x (Todoist API v1):** Task IDs are strings, `is_completed` is now `checked`, `created_at` is now `added_at`, `comment_count` is now `note_count`, and `order` is now `child_order`. See the [migration guide](https://github.com/FabianBeiner/Todoist-PHP-API-Library/blob/main/docs/MIGRATION-3.0.md).

The method list is on the [Home](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Home) page.

## Get active tasks

Method:
```php
getAllTasks(array $optionalParameters = []);
```

Examples:
```php
$tasks = $Todoist->getAllTasks(); // all active tasks, all pages
$tasks = $Todoist->getAllTasks(['project_id' => '1234567890']);
$tasks = $Todoist->getAllTasks(['filter' => 'today | overdue', 'lang' => 'de']);
```

All pages are returned as one flat array. Caller `limit` and `cursor` are ignored. In filter mode only `filter` and `lang` are supported; any other parameter throws `InvalidArgumentException`.

---

## Create a new task

Method:
```php
createTask(string $content, array $optionalParameters = []);
```

Example:
```php
$task = $Todoist->createTask('Buy milk', [
    'due_string' => 'tomorrow',
    'priority' => 2,
]);
// ['id' => '...', 'content' => 'Buy milk', 'checked' => false, 'added_at' => '...', ...]
```

`content` is required; empty or whitespace-only content returns `false` without a request. Optional parameters are passed through to the API v1 body, for example `description`, `project_id`, `section_id`, `parent_id`, `labels`, `priority`, `due_*`, `assignee_id`, `duration`, `duration_unit`, and `deadline_date`. When `due_string` is present and `due_lang` is absent, the constructor language is used.

---

## Get an active task

Method:
```php
getTask(string $taskId);
```

Example:
```php
$task = $Todoist->getTask('1234567890');
// ['id' => '1234567890', 'content' => 'Buy milk', 'checked' => false, ...]
```

An invalid ID returns `false`; a missing task throws `TodoistException` (404).

---

## Update a task

Method:
```php
updateTask(string $taskId, array $optionalParameters = []);
```

Example:
```php
$task = $Todoist->updateTask('1234567890', [
    'content' => 'Buy oat milk',
    'child_order' => 2,
]);
// Returns the updated task array.
```

Use `child_order` in updates (`order` is the REST v2 name). Optional parameters are passed through, including `content`, `description`, `labels`, `priority`, `due_*`, `assignee_id`, `duration`, `duration_unit`, and `deadline_date`. An invalid ID returns `false`.

---

## Close a task

Method:
```php
closeTask(string $taskId);
```

Example:
```php
$success = $Todoist->closeTask('1234567890'); // true on success
```

An invalid ID returns `false`; an HTTP error throws `TodoistException`.

---

## Reopen a task

Method:
```php
reopenTask(string $taskId);
```

Example:
```php
$success = $Todoist->reopenTask('1234567890'); // true on success
```

An invalid ID returns `false`; an HTTP error throws `TodoistException`.

---

## Delete a task

Method:
```php
deleteTask(string $taskId);
```

Example:
```php
$success = $Todoist->deleteTask('1234567890'); // true on success
```

An invalid ID returns `false`; an HTTP error throws `TodoistException`.

---

Task URLs are `https://app.todoist.com/app/task/<id>`. The API no longer returns `url`.
