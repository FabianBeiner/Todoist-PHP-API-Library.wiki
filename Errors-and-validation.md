# Errors and validation

## Local validation

The client rejects invalid input before sending a request, so malformed values never reach a URL or request body.

### IDs

Every method that takes an ID requires a non-empty URL-safe ID: letters, digits, `_`, and `-` only. Invalid IDs return `false` and no request is sent.

```php
$Todoist->getTask('123/../../projects/555'); // false, no request
```

`getAllSections()` additionally accepts `null` or an empty string to list all sections.

### Required text

Task content, comment text, project names, label names, section names, and shared-label names must contain at least one non-whitespace character. Empty and whitespace-only values return `false` before a request is sent.

```php
$Todoist->createTask('   '); // false, no request
```

### Method-specific rules

- `getAllComments()` and `createComment()` accept only `task` or `project` as the comment type; anything else throws `InvalidArgumentException`.
- `getAllTasks(['filter' => ...])` supports only `filter` and `lang` in filter mode. Any other parameter throws `InvalidArgumentException`.
- `updateSection()` requires a new section name.
- The constructor throws `TodoistException` for an empty token or a token containing control characters. An unknown language code falls back to `en`.

## HTTP errors

With the default configuration, non-2xx responses throw `FabianBeiner\Todoist\TodoistException`:

| Status | Message |
| --- | --- |
| 400 | The API error message when present, otherwise `Bad request` |
| 401 / 403 | `Unable to access the API. Is the API token valid?` |
| 402 | A premium-only feature was used by a non-premium account |
| 404 | `Resource not found` |
| 429 | Rate-limit message, including `Retry-After` when present |
| 500 / 502 | Server error |
| Other | `Unexpected API response (HTTP <code>)` |

`getCode()` returns the HTTP status for these exceptions. The client does not retry automatically; handle retry timing yourself, especially for `429`.

A successful `204 No Content` response is treated as success: `[]` for array-returning methods and `true` for delete-style methods. A 2xx response with invalid JSON throws `TodoistException`.

Upstream error text from the response body is stripped of control characters and capped at 300 bytes before it is placed in the exception message. The client never includes the API token in exception messages.

```php
use FabianBeiner\Todoist\TodoistException;

try {
    $task = $Todoist->getTask($taskId);
} catch (TodoistException $e) {
    echo $e->getMessage(); // safe to log or display
    echo $e->getCode();    // HTTP status for API errors
}
```

## Transport errors

Connection failures, timeouts, and other transport problems throw Guzzle exceptions (`GuzzleHttp\Exception\GuzzleException`). The default client uses a 15-second connect timeout and a 15-second request timeout; override them through the third constructor argument.

## Pagination

`getAll*` methods request `limit=200` and follow `next_cursor` until it is `null`, then return one flat array. Malformed envelopes throw `TodoistException`: a non-array `results` field, a non-string cursor, or a cursor that repeats.
