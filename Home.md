Welcome to the j-red wiki!

# The Core Nodes

* [Function](Function)
* [Template](Template)

## Template

The Template node uses [Mustache.java](https://github.com/spullara/mustache.java) templating language to generate the result.

For example, a template of:

``` mustache
This is the payload: {{payload.asString}}!
```

Will replace `{{payload.asString}}` with the value of the message's `payload` property.

