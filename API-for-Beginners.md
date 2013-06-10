Put simply, an [API](http://en.wikipedia.org/wiki/Api) is a formal line of communication between two programs.  A [REST](http://en.wikipedia.org/wiki/Representational_state_transfer) API is one that utilizes [inherent features of the Web](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) to transfer data between a client (you) and a server (them). It's important to note that APIs aren't designed to be exposed to you, the end user, except through intermediary programs. Remember this when you're experimenting directly with the API; otherwise you may get frustrated.

Omeka's REST API provides an endpoint against which you can query resources. There are four queries you can make:

* GET one or more resources
* POST (create) a new resource
* PUT (update) an existing resource
* DELETE a resource