# Writing Functions

The Function node allows Java code to be run against the messages that are passed through it.

The message is passed in as an object called `msg`. By convention it will have a `msg.payload` property containing the body of the message. In order to access `msg.payload` property from Java code you write:

```java
JtonElement payload = msg.get("payload");
```

Other nodes may attach their own properties to the message, and they should be described in their documentation.

* Writing a Function
* Sending to multiple outputs
* Sending multiple messages
* Sending messages asynchronously
* Logging events
* Handling errors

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