To connect to a XSockets.NET controller from you angular application (controller) 


    xsocketsControllerFactory(string): Promise


Should look something like this in your controller


    angular.module("exampleControllers").controller("myController",
    ["$scope", "xsocketsController",
        function ($scope, xsocketsController) {
          
			xsocketsController("myXSocketsController").then(function(ctrl){

				// do stuff with the XSockets.NET controller instace connected

			}).catch(function(err){
				// do stuff with the error
			});;          


        }]);

