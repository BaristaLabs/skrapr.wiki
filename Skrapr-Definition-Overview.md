The Skrapr definition is the starting point to writing a Skrapr. A 'definition' is a plain 'ol JSON document that contains a name, some startup tasks, and rules which contain tasks to accomplish when the rules match the current state of the browser.

Here's an example definition that automates google searches:

``` JSON
{
  "name": "Google",
  "startup": [
    {
      "name": "Navigate",
      "url": "https://www.google.com",
      "force": true
    }
  ],
  "rules": [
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
  ]
}
```

When this definition is run with Skrapr, it will instruct the browser to Navigate to google, then type "Hello, World!" followed by a carriage return. 


Let's dig in a little deeper and define some things:

Skrapr uses the notion of a 'Task' as a unit of work. Tasks instruct the browser to perform actions. See the available [tasks here](Tasks-Reference)

There is a main 'flow' that is a queue of Task.

Rules are evaluated after each task completes on the main flow. Rules allow additional tasks to be added to the main flow based on certain conditions. See the available [rules here](Rules-Reference)

Other top level definition properties:

 - ```description``` gets the description of the Skrapr
 - ```blockedUrls``` url patterns that will be blocked from loading. Useful to block ads, tracking or heavy resources from loading. 
 - ```shutdown``` a list of tasks that will be run after the main flow is complete.
 - ```schedule``` defines a schedule for repeating definitions
 