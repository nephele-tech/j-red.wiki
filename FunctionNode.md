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

## Java `import` statement

In Java, the `import` statement is used to bring certain classes or the entire packages, into visibility. As soon as imported, a class can be referred to directly by using only its name.

The `import` statement is a convenience to the programmer and is not technically needed to write complete Java program. If you are going to refer to some few dozen classes into your function, the `import` statement will save a lot of time and typing also.

Below is the general form of the import statement for a java function:

```java
//@import pkg1[.pkg2].classname
```

Here, pkg1 is the name of top-level package, and pkg2 is the name of subordinate package inside outer package separated by dot (.). Finally, you specify an explicit _classname_, **a star (*), that indicates that the Java compiler should import the full package is not supported**.

All the basic Java classes included with Java are stored in a package called `java`. The fundamental language functions are stored in a package inside of the `java` package i.e., `java.lang`. Usually, you have to import every package or class which you want to use, but since Java is useless without a lot of the functionality in `java.lang` package, it is implicitly imported by the compiler for all the programs. Also implicitly imported are the following classes:

* `com.veracloud.jton.JTON`
* `com.veracloud.jton.JtonElement`
* `com.veracloud.jton.JtonObject`
* `com.veracloud.jton.JtonArray`
* `com.veracloud.jton.JtonPrimitive`
* `com.veracloud.jton.JtonNull`
* `com.veracloud.jton.serialization.JsonSerializer`
* `com.veracloud.jton.serialization.SerializationException`
* `java.util.logging.Logger`
* `java.util.logging.Level`


# Multiple outputs

The function edit dialog allows 