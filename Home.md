Welcome to the j-red wiki!

# The Core Nodes

* [Function](#function)
* [Template](#template)

## Function

The Function node allows Java code to be run against the messages that are passed through it.

A complete guide for using the Function node is available [here](FunctionNode).

## Template

The Template node uses [Mustache](https://github.com/spullara/mustache.java) templating language to generate the result.

For example, a template of:

``` mustache
This is the payload: {{payload}} !
```

Will replace `{{payload}}` with the value of the message's `payload` property.

By default, Mustache will replace certain characters with their HTML escape codes. To stop that happening, you can use triple braces: {{{payload}}}.

Mustache supports simple loops on lists. For example, if `msg.payload` contains an array of names, such as: ["Nick", "Dave", "Claire"], the following template will create an HTML list of the names:

```mustache
<ul>
{{#payload}}
  <li>{{asString}}</li>
{{/payload}}
</ul>
```
```html
<ul>
  <li>Nick</li>
  <li>Dave</li>
  <li>Claire</li>
</ul>
```

The node will set the configured message or context property with the result of the template. If the template generates valid JSON or YAML content, it can be configured to parse the result to the corresponding JavaScript Object.