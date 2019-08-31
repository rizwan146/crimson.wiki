# The Dream
The goal we are trying to accomplish is to provide a high-level GUI library for Ruby. Like any library, we should think about extensibility during the design phase. This also means that the library should be platform-independent and easily embed-able into other applications without much effort. There are many existing GUI libraries available for Ruby already, but they are either extremely outdated, no longer maintained, or don't provide an attractive interface.

At the moment, the best software GUIs are implemented as some form of a web application. As such, the basic use-case of this library is to use Ruby as means of developing those web applications. Since web applications are ultimately implemented using a combination of HTML, CSS, and JavaScript, we will need to develop a means of translating Ruby to any of those web languages (and vice versa). Note that library users should not have to write a single line of JavaScript code.

# Communication
The first problem we will need solve is the interfacing between Ruby code to JavaScript code so that we can **create**, **update**, or **destroy** content within our web application. For starters, the communication can be done using WebSockets where the WebSocket server is implemented using Ruby, and the WebSocket client is implemented using JavaScript. Below is rough design on how this can be done:

![](https://github.com/rizwan146/crimson/blob/master/doc/images/prelim-ruby-js-comms.png)

We will need to come up with our own protocol between the ClientInteractor and ServerInteractor. For now, our protocol data can be in the JSON format, since it is the easiest to understand, and easiest to implement. The following are examples messages of what the ClientInteractor (on the server), can send to the ServerInteractor (on the client):

```JavaScript
// For creating a new DOM Element
{
    id: "dom-element-id-here",
    tag: "div", // or any html tag
    value: "Hello World", // value between tags
    children: [ // Dom element children objects
        {
            id: "child-dom-element-id",
            value: "..."
        }
    ],
    style: { // css styles
        color: "red"
    },
    action: "create"
}

// For updating
{
    id: "child-dom-element-id",
    value: "Update Hello World",
    action: "update"
}

// For Destroying
{
    id: "dom-element-id-here"
    action: "destroy"
}
```

The ServerInteractor will delegate the creation of the DOM Element to the Creator class, if the message contains a "create" action, and similarly delegate the "update" action to the Updater class, and "destroy" action to the Destroyer class.

## Object Creation (Ruby side)

## Object Creation (JavaScript side)

## Object Updating (Ruby side)

## Object Updating (JavaScript side)

## Object Destroying (Ruby side)

## Object Destroying (JavaScript side)