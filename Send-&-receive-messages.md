XSockets.NET support both RPC ( Intelligent RPC ) as well a common publish and subscribe pattern.   The xsocketsController API for angular gives you the option to choose one or combine those different approaches to sending &  receive messages.

As for now provider dont implement the XSockets.NET BinaryMessages. 


###RPC

#### on(a,b) - add a listener for a topic

    controllerInstance.on(string: topic, function: fn) 


#### invoke(a,b)  - send a message on a specific topic

    controllerInstace.invoke(string:topic, object:data)

#### off(a) - removes the listener for the specified topic

    controllerInstance(string:topic)

*** Not the client will recive messages on the certain topic , but will not dispatch to any event dispatcher within you application.. 


###RPC Example

This example shows how to send and recive messages on the topic 'foo'.  assume that whre have a Array of chatMessages (`$scope.chatmessages = []`) bound to our view and controller, you get the point?

    xsocketsController("foo")then(function(controllerInstance){

		// we are not connected to the foo controller

		// listen for the topic "chatmessage" in foo (controllerInstance)
	
		controllerInstance.on("chatmessage" function(message) {

			$scope.chatmessages.push(message);

		});

		// this is tied to our view using ng-click
		$scope.sendChatMessage = function(){
			 controllerInstance.invoke("chatmessage",{say:"What"});
		});

    });


##Publish & Subscribe

The difference between XSockets.NET's RPC (Intelligent RPC) and publish & subscribe is infact quite small.  When you are using the RPC pattern ( i.e on, invoke) the client doest notify the server, it just sends and recives and dispatches any inbound / outbound messages on th specified topic.  When using publish & subscribe the client notifies the XSockets.Controller (server side ) that it wants to establish a subscription. When the server publishes a messages, it actually verifies that the connected client "subscribes" to the topic.

#### subscribe(a,b) - Establish a subscription to a topic 

    controllerInstance.subscribe(string:topic, function:fn


#### publish(a,b) - Publish a messages in a specific topic

    controllerInstance.publish(string:topic,object:data)

#### unsibscribe(a) - Remove the subscription onb a spcific topic

    controllerInstance.unsubscribe(string: topic);


