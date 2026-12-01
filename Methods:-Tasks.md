# Tasks

> **Version 3.0 (Todoist API v1):** Task IDs are strings, `is_completed` is now `checked`, `created_at` is now `added_at`, `comment_count` is now `note_count`, and `order` is now `child_order`. See the [migration guide](https://github.com/FabianBeiner/Todoist-PHP-API-Library/blob/main/docs/MIGRATION-3.0.md).

The method list is on the [Home](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Home) page.

## Methods

```php
getAllTasks(array $optionalParameters = []);
createTask(string $content, array $optionalParameters = []);
getTask(string $taskId);
updateTask(string $taskId, array $optionalParameters = []);
closeTask(string $taskId);
reopenTask(string $taskId);
deleteTask(string $taskId);
```

## Notes

- `getAllTasks()` returns a flat array of all pages. Caller `limit`/`cursor` are ignored.
- `getAllTasks(['filter' => 'today | overdue', 'lang' => 'de'])` routes to the API v1 filter endpoint. Only `filter` and `lang` are supported in filter mode.
- Optional parameters are passed through to the API v1 body. Use `child_order` when updating, and `duration`, `duration_unit`, `deadline_date` as needed.
- Task URLs are `https://app.todoist.com/app/task/<id>`. The API no longer returns `url`.
