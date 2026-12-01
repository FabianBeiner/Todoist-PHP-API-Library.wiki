# Todoist PHP API Library – Wiki

> **Version 3.x (Todoist API v1):** This library uses the unified Todoist API v1. See the [migration guide](https://github.com/FabianBeiner/Todoist-PHP-API-Library/blob/main/docs/MIGRATION-3.0.md) for changed field names, pagination, error handling, and removed fields.

This Wiki is the method reference. Installation and a quick-start example live in the [README](https://github.com/FabianBeiner/Todoist-PHP-API-Library#quick-start). The [official API v1 documentation](https://developer.todoist.com/api/v1/) lists the optional parameters each endpoint accepts.

## Common behavior

- `getAll*` methods fetch every page and return one flat array. Caller-supplied `limit` and `cursor` are ignored.
- Invalid input is rejected locally with `false` and no request is sent. IDs must match `[A-Za-z0-9_-]+`; required text must contain at least one non-whitespace character.
- Non-2xx responses throw `FabianBeiner\Todoist\TodoistException`; API errors set the exception code to the HTTP status. See [Errors and validation](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Errors-and-validation).
- Transport failures throw a `GuzzleHttp\Exception\GuzzleException`. The default connect and request timeouts are 15 seconds each.

## [“Projects” methods and examples](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Projects#projects-methods-and-examples)

* [Get all projects](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Projects#get-all-projects)
* [Create a new project](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Projects#create-a-new-project)
* [Get a project](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Projects#get-a-project)
* [Update a project](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Projects#update-a-project)
* [Delete a project](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Projects#delete-a-project)
* [Get all collaborators](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Projects#get-all-collaborators)

## [“Sections” methods and examples](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Sections)

* [Get all sections](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Sections#get-all-sections)
* [Create a new section](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Sections#create-a-new-section)
* [Get a single section](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Sections#get-a-single-section)
* [Update a section](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Sections#update-a-section)
* [Delete a section](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Sections#delete-a-section)

## [“Tasks” methods and examples](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Tasks)

* [Get active tasks](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Tasks#get-active-tasks)
* [Create a new task](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Tasks#create-a-new-task)
* [Get an active task](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Tasks#get-an-active-task)
* [Update a task](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Tasks#update-a-task)
* [Close a task](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Tasks#close-a-task)
* [Reopen a task](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Tasks#reopen-a-task)
* [Delete a task](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Tasks#delete-a-task)

## [“Comments” methods and examples](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Comments#comments-methods-and-examples)

* [Get all comments](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Comments#get-all-comments)
* [Create a new comment](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Comments#create-a-new-comment)
* [Get a comment](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Comments#get-a-comment)
* [Update a comment](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Comments#update-a-comment)
* [Delete a comment](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Comments#delete-a-comment)

## [“Labels” methods and examples](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Labels#labels-methods-and-examples)

* [Get all labels](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Labels#get-all-labels)
* [Create a new label](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Labels#create-a-new-label)
* [Get a label](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Labels#get-a-label)
* [Update a label](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Labels#update-a-label)
* [Delete a label](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Labels#delete-a-label)
* [Get all shared labels](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Labels#shared-labels)
* [Rename shared labels](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Labels#shared-labels)
* [Remove shared labels](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Methods:-Labels#shared-labels)

## [Errors and validation](https://github.com/FabianBeiner/Todoist-PHP-API-Library/wiki/Errors-and-validation)

Local `false` returns, HTTP exceptions, transport failures, and pagination behavior.
