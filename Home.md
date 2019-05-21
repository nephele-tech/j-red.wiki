Welcome to the j-red wiki!

# The Core Nodes

* [Inject](#inject)
* [Debug](#debug)
* [Function](#function)
* [Change](#change)
* [Switch](#switch)
* [Template](#template)

## Inject

The Inject node can be used to manual trigger a flow by clicking the node’s button within the editor. It can also be used to automatically trigger flows at regular intervals.

The message sent by the Inject node can have its payload and topic properties set.

The payload can be set to a variety of different types:

* flow or global context property value
* String, number, boolean, Buffer or Object
* Timestamp in milliseconds since January 1st, 1970

## Debug

The Debug node can be used to display messages in the Debug sidebar within the editor.

The sidebar provides a structured view of the messages it is sent, making it easier to explore the message.

Alongside each message, the debug sidebar includes information about the time the message was received and which Debug node sent it. Clicking on the source node id will reveal that node within the workspace.

The button on the node can be used to enable or disable its output. It is recommended to disable or remove any Debug nodes that are not being used.

The node can also be configured to send all messages to the runtime log, or to send short (32 characters) to the status text under the debug node.

The page on [Working with messages](WorkingWithMessages) gives more information about using the Debug sidebar.

## Function

The Function node allows Java code to be run against the messages that are passed through it.

A complete guide for using the Function node is available [here](FunctionNode).

## Change

The Change node be used to modify a message’s properties and set context properties without having to resort to a Function node.

Each node can be configured with multiple operations that are applied in order. The available operations are:

* **Set** - set a property. The value can be a variety of different types, or can be taken from an existing message or context property.
* **Change** - search and replace parts of a message property.
* **Move** - move or rename a property.
* **Delete** - delete a property.

When setting a property, the value can also be the result of a JSONata expression. JSONata is a declarative query and transformation language for JSON data.

## Template

The Template node uses [Mustache](https://github.com/spullara/mustache.java) templating language to generate the result.

For example, a template of:

``` mustache
This is the payload: {{payload}} !
```

Will replace `{{payload}}` with the value of the message's `payload` property.

By default, Mustache will replace certain characters with their HTML escape codes. To stop that happening, you can use triple braces: {{{payload}}}.

Mustache supports simple loops on lists. For example, if `msg.payload` contains an array of names, such as: `["Nick", "Dave", "Claire"]`, the following template will create an HTML list of the names:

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

The node will set the configured message or context property with the result of the template. If the template generates valid JSON or YAML content, it can be configured to parse the result to the corresponding JTON object.