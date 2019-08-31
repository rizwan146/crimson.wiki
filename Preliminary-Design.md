# The Dream
The goal we are trying to accomplish is to provide a high-level GUI library for Ruby. Like any library, we should think about extensibility during the design phase. This also means that the library should be platform-independent and easily embed-able into other applications without much effort. There are many existing GUI libraries available for Ruby already, but they are either extremely outdated, no longer maintained, or don't provide an attractive interface.

At the moment, the best software GUIs are implemented as some form of a web application. As such, the basic use-case of this library is to use Ruby as means of developing those web applications. Since web applications are ultimately implemented using a combination of HTML, CSS, and JavaScript, we will need to develop a means of translating Ruby to any of those web languages (and vice versa).

# Communication
The first problem we will need solve is the interfacing between Ruby code to JavaScript code so that we can **create**, **update**, or **destroy** content within our web application. For starters, the communication can be done using WebSockets where the WebSocket server is implementing using Ruby, and the WebSocket client is implemented using JavaScript. Below is rough design on how this can be done:

![](https://github.com/rizwan146/crimson/blob/master/doc/images/prelim-ruby-js-comms.png)