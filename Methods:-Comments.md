# “Comments” methods and examples

> **Version 3.x (Todoist API v1):** Comment IDs are strings, `attachment` is now `file_attachment`, `posted` is now `posted_at`, and comments no longer return `task_id`/`project_id`. See the [migration guide](https://github.com/FabianBeiner/Todoist-PHP-API-Library/blob/main/docs/MIGRATION-3.0.md).

## Validation

- An invalid `$commentType` throws `InvalidArgumentException`.
- Invalid comment, task, or project IDs return `false` without sending a request.
- Empty or whitespace-only comment content returns `false` without sending a request.

## Get all comments

Method:
```php
getAllComments(string $commentType, string $typeId); // $commentType is "task" or "project"

// Alternatives:
getAllCommentsByTask(string $taskId);
getAllCommentsByProject(string $projectId);
```

Example:
```php
$comments = $Todoist->getAllCommentsByTask('1234567890');

// All pages are returned as a flat array.
// [
//   [
//     'id' => '2214937295',
//     'content' => 'Remember the budget!',
//     'posted_at' => '2017-11-15T18:51:13Z',
//     'posted_uid' => '123',
//     ...
//   ],
// ]
```

The API v1 comment object does not include `task_id` or `project_id`; use the task or project you queried.

---

## Create a new comment

Method:
```php
createComment(string $commentType, string $typeId, string $comment, array $optionalParameters = []);
createCommentForTask(string $taskId, string $comment, array $optionalParameters = []);
createCommentForProject(string $projectId, string $comment, array $optionalParameters = []);
```

Example:
```php
$comment = $Todoist->createCommentForTask('1234567890', 'But I got money!');
// ['id' => '2214942717', 'content' => 'But I got money!', 'posted_at' => '...', 'posted_uid' => '...']

$comment = $Todoist->createCommentForTask('1234567890', 'Report attached', [
    'uids_to_notify' => [123456],
    'attachment' => $attachment, // API v1 attachment object
]);
```

Required `content` and `task_id`/`project_id` win over the same keys in the optional array. The opposite ID field is removed.

---

## Get a comment

Method:
```php
getComment(string $commentId);
```

Example:
```php
$comment = $Todoist->getComment('2214942717');
// ['id' => '2214942717', 'content' => '...', 'posted_at' => '...', 'posted_uid' => '...']
```

---

## Update a comment

Method:
```php
updateComment(string $commentId, string $content);
```

Example:
```php
$comment = $Todoist->updateComment('2214942717', 'OK OK. I got _some_ money.');
// Returns the updated comment array. The API v1 update body only accepts content.
```

---

## Delete a comment

Method:
```php
deleteComment(string $commentId);
```

Example:
```php
$success = $Todoist->deleteComment('2214942717');
// true on success; throws TodoistException on an HTTP error.
```
