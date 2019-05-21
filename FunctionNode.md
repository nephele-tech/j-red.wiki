# Writing Functions

The Function node allows Java code to be run against the messages that are passed through it.

The message is passed in as an object called `msg`. By convention it will have a `msg.payload` property containing the body of the message. In order to access `msg.payload` property from Java code you write:

```java
JtonElement payload = msg.get("payload");
```

Other nodes may attach their own properties to the message, and they should be described in their documentation.

## Writing a Function

The code entered into the Function node represents the _body_ of the function. The most simple function simply retyrns the message exactly as-is:

```java
return msg;
```

If the function returns `null`, then no message is passed on and the flow ends.

The function must always return a msg object. Returning a number or string will result in an error.

The returned message object does not need to be the same object as was passed in; the function can construct a completely new object before returning it. For example:

```java
JtonObject newMsg = new JtonObject()
    .set("payload", msg.get("payload"));

return newMsg;
```

> Note: constructing a new message object will lose any message properties of the received message. This will break some flows, for example the HTTP In/Response flow requires the `msg.req` and `msg.res` properties to be preserved end-to-end. In general, function nodes should return the messages object they were passed having mage any changes to its properties.

## Java `import` statement

In Java, the `import` statement is used to bring certain classes or the entire packages, into visibility. As soon as imported, a class can be referred to directly by using only its name.

The `import` statement is a convenience to the programmer and is not technically needed to write complete Java program. If you are going to refer to some few dozen classes into your function, the `import` statement will save a lot of time and typing also.

Below is the general form of the import statement for a java function:

```java
//@import pkg1[.pkg2].classname
```

Here, pkg1 is the name of top-level package, and pkg2 is the name of subordinate package inside outer package separated by dot (.). Finally, you specify an explicit _classname_, **a star (*), that indicates that the Java compiler should import the full package is not supported**.

All the basic Java classes included with Java are stored in a package called `java`. The fundamental language functions are stored in a package inside of the `java` package i.e., `java.lang`. Usually, you have to import every package or class which you want to use, but since Java is useless without a lot of the functionality in `java.lang` package, it is implicitly imported by the compiler for all the programs. Also implicitly imported are the following classes:

* `com.nepheletech.jton.*`
* `com.nepheletech.jred.runtime.util.JRedUtil`

## Multiple Outputs

The function edit dialog allows the number of outputs to be changed. If there is more than one output, an array of messages can be returned by the function to send to the outputs.

This makes it easy to write a function that sends the message to different outputs depending on some condition. For example, this function would send anything on topic banana to the second output rather than the first:

```java
if ("banana".equals(msg.getAsString("topic", null))) {
    return new JtonArray()
        .push(JtonNull.INSTANCE)
        .push(msg);
} else {
    return new JtonArray()
        .push(msg)
        .push(JtonNull.INSTANCE);
}
```

The following example passes the original message as-is on the first output and a message containing the payload length is passed to the second output:

```java
JtonObject newMsg = new JtonObject()
    .set("payload", msg.getAsString("payload").length());

return new JtonArray()
    .push(msg)
    .push(newMsg);
```

## Multiple Messages

A function can return multiple messages on an output by returning an array of messages within the returned array. When multiple messages are returned for an output, subsequent nodes will receive the messages one at a time in the order they were returned.

In the following example, `msg1`, `msg2`, `msg3` will be sent to the first output. `msg4` will be sent to the second output.

```java
JtonObject msg1 = new JtonObject()
    .set("payload", "first out of output 1");
    
JtonObject msg2 = new JtonObject()
    .set("payload", "second out of output 1");
    
JtonObject msg3 = new JtonObject()
    .set("payload", "third out of output 1");

JtonObject msg4 = new JtonObject()
    .set("payload", "only message from output 2");
    
return new JtonArray()
    .push(new JtonArray()
        .push(msg1)
        .push(msg2)
        .push(msg3))
    .push(msg4);
```

The following example splits the received payload into individual words and returns a message for each of the words.

```java
JtonArray outputMsgs = new JtonArray();
String[] words = msg.getAsString("payload", "").split(" ");
for (String w : words) {
    outputMsgs.push(new JtonObject()
        .set("payload", w));
}

return new JtonArray()
    .push(outputMsgs);
```

## Sending messages asynchronously

If the function needs to perform an asynchronous action before sending a message it cannot return the message at the end of the function.

Instead, it must make use of the `node.send()` function, passing in the message(s) to be sent. For example:

```java
new Thread() {
    public void run() {
        node.send(new JtonObject()
            .set("payload", "asyc msg"));
    }
}.start();

return null;
```

In the following example, `msg1`, `msg2`, `msg3` will be sent asynchronously to the first output. `msg4` will be sent asynchronously to the second output.

```java
new Thread() {
    public void run() {
        JtonObject msg1 = new JtonObject()
            .set("payload", "first out of output 1");
            
        JtonObject msg2 = new JtonObject()
            .set("payload", "second out of output 1");
            
        JtonObject msg3 = new JtonObject()
            .set("payload", "third out of output 1");
        
        JtonObject msg4 = new JtonObject()
            .set("payload", "only message from output 2");
            
        node.send(new JtonArray()
            .push(new JtonArray()
                .push(msg1)
                .push(msg2)
                .push(msg3))
            .push(msg4));
    }
}.start();

return null;
```

If you do use asynchronous callback code in your functions then you may need to tidy up any outstanding requests, or close any connections, whenever the flow gets re-deployed. You can do this by adding a `close` event handler.

```java
node.setCloseHandler(new Runnable() {
    public void run() {
        // tidy up any async code here - shutdown connections and so on.
    }
});
```
## Logging events

If a node needs to log something to the console, it can use one of the follow functions:

```java
node.log("Something happened");
node.warn("Something happened you should know about");
node.error("Oh no, something bad happened");
```

The warn and error messages also get sent to the flow editor debug tab.

For finer grained logging, `node.trace()` and `node.debug()` are also available.

## Handling errors

If the function encounters an error that should halt the current flow, it should return `null`. To trigger a Catch node on the same tab, the function should throw a Java runtime exception:

```java
throw new RuntimeException("hit an error");
```

## Storing data

Aside from the msg object, the function can also store data in the context store.

TODO: More information about Context within J-RED is available here.

In the Function node there are three predefined variables that can be used to access context:

* `context` - the node's local context
* `flow` - the flow scope context
* `global` - the global scope context

The following examples use `flow` context, but apply equally well to `context` and `global`.

> Note: these predefined variables are a feature of the Function node. If you are creating a custom node, check the Creating Nodes guide for how to access context.

To get a value from context:

```java
int val = flow.getAsInt("count");
```

To set a value:

```java
flow.set("count", 123);
```

The following example maintains a count of how many times the function has been run:

```java
// initialize the counter to 0 if it doesn't exist already
int count = context.getAsInt("count", 0);
count += 1;

// store the value back
context.set("count", count);

// make it part of the outgoing msg object
msg.set("payload", count);

return msg;
```

## Adding Status

The function node can also provide it's own status decoration in the same way that other nodes can. To settle status, call the `node.setStatus(...)` method. For example:

```java
node.status(new JtonObject()
    .set("fill", "red")
    .set("shape", "ring")
    .set("text", "disconnected"));
    
node.status(new JtonObject()
    .set("fill", "green")
    .set("shape", "dot")
    .set("text", "connected"));

node.status("Just text status");

node.status(new JtonObject());   // to clear the status

return msg;
```

Any status updates can then also be caught by the Status node.

## API Reference

The following objects are available within the Function node.

### `node`

* `node.getId()` : the id of the Function node
* `node.getName()` : the name of the Function node
* `node.setStatus(..)` : update the node status
* `node.send(..)` : send a message

### `context`

* `context.get(..)` : get a node-scoped context property
* `context.set(..)` : set a node-scoped context property

### `flow`

* `flow.get(..)` : get a flow-scoped context property
* `flow.set(..)` : set a flow-scoped context property

### `global`

* `global.get(..)` : get a global-scoped context property
* `global.set(..)` : set a global-scoped context property

### JRedUtil

* `JtonElement getObjectProperty(JtonObject msg, String expr)` : get a property of an object
* `void setObjectProperty(final JtonObject msg, String prop, JtonElement value, boolean createMissing)` : set a property of an object
* `JtonElement evaluateJSONataExpression(JtonObject msg, String expr)` : evaluate a JSONata expression
* `byte[] toBuffer(JtonArray byteArray)` : 
* `JtonArray toByteArray(byte[] buffer)` : 

### JSonParser

* `JtonElement parse(..)` : parses the specified JSON string into a parse tree

