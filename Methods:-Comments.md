# “Comments” methods and examples

## Get all comments
Method:
```php
getAllComments($type, $typeId); // $type has to be "project" or "task"

// Alternatives:
getAllCommentsByTask($taskId);
getAllCommentsByProject($projectId);
```

Example:
```php
$allComments = $Todoist->getAllComments('project', '2168427837');
print_r($allComments);

Array
(
    [0] => stdClass Object
        (
            [id] => 2214937295
            [project_id] => 2168427837
            [posted] => 2017-11-15T18:51:13Z
            [content] => Remember the budget!  :-o 
        )
)
```

---

## Create a new comment
Method:
```php
createComment($type, $typeId, $comment); // $type has to be "project" or "task"

// Alternatives:
createCommentForTask($taskId, $comment);
createCommentForProject($projectId, $comment);
```

Example:
```php
$comment = $Todoist->createComment('project', '2168427837', 'But I got money!');
print_r($comment);

stdClass Object
(
    [id] => 2214942717
    [project_id] => 2168427837
    [posted] => 2017-11-15T19:17:50Z
    [content] => But I got money!
)
```