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



