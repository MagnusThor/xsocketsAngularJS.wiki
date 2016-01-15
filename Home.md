# xsocketsAngularJS wiki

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
			console.log("donkyController rtc open", ci)
		};

		rtc.on("chatmessage", function(data) {
			$scope.messages.unshift(data);
		});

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
				return xsocketsController("generic");
	    }]);



As you see we add the XSockets.Controller instance by using .factory.  ` xsocketsController("generic")` gives us an controllerInstance futher 
used as rtc within our `ng-controller`  ( donkyController )
