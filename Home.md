# xsocketsAngularJS wiki

You will find source code for the angular JS provider for XSockets.NET here - [https://github.com/MagnusThor/xsocketsAngularJS/tree/master/src](https://github.com/MagnusThor/xsocketsAngularJS/tree/master/src)

Please ,visit http://xsockets.net for the latest information about XSocket.NET.

_Note. This is not an offical XSockets.NET angular provider._


###Just an quick example

Have a look at the wiki pages for more info


    angular.module("exampleControllers").controller("goatController", 
    ["$scope", "xsocketsController",
	function($scope, xsocketsController)
	{
		console.clear();
		$scope.debug = [];
		xsocketsController("beard").then(function(beard)
		{
			console.log("beard promise in goat resolved", beard);
			beard.on("say", function(data)
			{
				$scope.debug.push(data);
			});
			$scope.sayBeard = function()
			{
				beard.invoke("say",
				{
					dt: new Date(),
					src: "beard"
				});
			};
			$scope.$on('$destroy', function(e)
			{
				beard.close();
			});
		});
		xsocketsController("goat").then(function(goat)
		{
			goat.on("say", function(data)
			{
				$scope.debug.push(data);
			});
			$scope.sayGoat = function()
			{
				goat.invoke("say",
				{
					dt: new Date(),
					src: "goat"
				});
			};
			$scope.$on('$destroy', function(e)
			{
				goat.close();
			});
		});
	}
]);