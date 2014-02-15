# Huboard Events

Each event that HuBoard emits has a similar JSON schema with a standard `meta` hash
and a  unique `payload` object that is determined by its event type.

The meta key will always contain the following data:

<a name='event-meta' href="Events#event-meta">#</a>Key | Type | Description
---- | ---- | ----
action | string | the name of the event
identifier | number:string | a number or string used to identify what entity caused the event, usually the issue number
timestamp | string | iso8601 timestamp of when the event was created
user | object | a slimmed down [github user](http://developer.github.com/v3/users/#response-3) of the signed in user who triggered the event
correlationId | string | special string used by HuBoard to related events piped to the client
repo_full_name | string | used to identify the GitHub repository ie; `rauhryan/huboard`


[Test link](Events#event-meta)

***
### IssueMovedEvent

Triggered when a user drags a card into a new column

##### meta.action
  `moved`


##### Payload
Key | Type | Description
---- | ---- | ----
issue | object | the [github issue](http://developer.github.com/v3/issues/#response) that was moved
column | object | the destination column
previous | object | the previous column the issues was dragged from

***
### IssueReorderedEvent

##### meta.action
  `reordered`

Triggered when a user reorders an issue in the same column

##### Payload
Key | Type | Description
---- | ---- | ----
issue | object | the [github issue](http://developer.github.com/v3/issues/#response) that was moved
column | object | the column the issue is in

***
### IssueAssignedEvent

##### meta.action
  `assigned`

Triggered when a user assigns an issue

##### Payload
Key | Type | Description
---- | ---- | ----
issue | object | the [github issue](http://developer.github.com/v3/issues/#response) that was moved
user | object | a slimmed down [github user](http://developer.github.com/v3/users/#response-3) of the signed in user who triggered the event

***
### IssueMilestoneChangedEvent

##### meta.action
  `milestone_changed`

Triggered when a user drags an issue into a milestone

##### Payload
Key | Type | Description
---- | ---- | ----
issue | object | the [github issue](http://developer.github.com/v3/issues/#response) that was moved
milestone | object | the [github milestone](http://developer.github.com/v3/issues/milestones/#response-1) 

***
### IssueClosedEvent

##### meta.action
  `issue_closed`

Triggered when a user closed an issue in HuBoard

##### Payload
Key | Type | Description
---- | ---- | ----
issue | object | the [github issue](http://developer.github.com/v3/issues/#response) that was moved


***
### IssueOpenedEvent

##### meta.action
  `issue_opened`

Triggered when a user opens an issue in HuBoard

##### Payload
Key | Type | Description
---- | ---- | ----
issue | object | the [github issue](http://developer.github.com/v3/issues/#response) that was moved


### IssueRepenedEvent

##### meta.action
  `issue_reopened`

Triggered when a user reopens an issue in HuBoard

##### Payload
Key | Type | Description
---- | ---- | ----
issue | object | the [github issue](http://developer.github.com/v3/issues/#response) that was moved

