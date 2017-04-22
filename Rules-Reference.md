
There is currently one type of rule, but this will change as development progresses.

### UrlPattern

Contains tasks that are run when the current page url matches the specified regular expression.

##### Example:

When the browser is on the main google landing page, type 'Hello, World!' into the search box and press enter.
``` JSON
{
  "type": "UrlPattern",
  "urlPattern": "^https://www.google.com/?$",
  "tasks": [
    {
      "name": "HumanTypeTask",
      "selector": "input.gsfi",
      "text": "Hello, world!{Enter}"
    }
  ]
}
```