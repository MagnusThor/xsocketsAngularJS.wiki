# xsocketsAngularJS provider - wiki & quick guide

You will find source code for the angular JS provider for XSockets.NET here - [https://github.com/MagnusThor/xsocketsAngularJS/tree/master/src](https://github.com/MagnusThor/xsocketsAngularJS/tree/master/src)

Please ,visit http://xsockets.net for the latest information about XSocket.NET.

_Note. This is not an offical XSockets.NET angular provider._


###Just an quick example

Have a look at the wiki pages for more info.


     angular.module("myApp").controller("donkyController",
	 ["$scope", "generic", function($scope, rtc) {

		$scope.message = {
			text: ""
		};

		$scope.messages = [];

		rtc.onopen = function(ci) {
			console.log("connected tp the 'generic' controller", ci)
		};

		// When a message is recievd , add the message to the array of messages
		rtc.on("chatmessage", function(data) {
			$scope.messages.unshift(data);
		});

		// When a user 'sends a message' , pass call invoke on the controllerInstance
		$scope.sendMessage = function(event) {
			if (event === 13) {
				rtc.invoke("chatmessage", {
					text: $scope.message.text,
					dt: new Date()
				});
				$scope.message.text = "";
			}
		};
	    }]).factory("generic", ["xsocketsController", 
			function(xsocketsController) {
				return xsocketsController("generic"); // get a controllerInstance 
	    }]);



As you see we add the XSockets.Controller instance by using .factory.  ` xsocketsController("generic")` gives us an controllerInstance futher 
used as rtc within our `ng-controller`  ( donkyController )

The `controllerInstance` in this case would be a 'connection' to a XSockets.NET controller names 'generic' .   I strongly recommend you to study the documentation regrding XSockets.NET controllers  at the following url -

[https://uffebjorklund.gitbooks.io/xsockets-net-5/content/controllers/index.html](https://uffebjorklund.gitbooks.io/xsockets-net-5/content/controllers/index.html)