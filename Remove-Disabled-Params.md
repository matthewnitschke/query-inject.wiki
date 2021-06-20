`"Remove Disabled Params"` is an optional convenience setting to explicitly remove query parameters that are disabled when the current url has a match.

### For example: 
If "Remove Disabled Params" is `true`, your url is: `http://google.com?foo=true`, there is a url matcher for `http://google.com*`, and you have a query inject param with a key of `foo`, that is disabled

Query inject will programmatically remove the `foo` query param

### Reasoning
Some websites strip query params that are unknown, others persist them. This option was added to make the action of enabling/disabling options in query inject force the changes to be applied to the url. Meaning, conceptually, unchecking a query parameter implies that you no longer want this parameter applied to your url.

This option is not enabled by default due to the potential added complexity that this option introduces