this wiki contains a quick intruduction how to use the xsockets.controller provider for angularJS 1.x

## Installation

At the moment there is no bower, npm nor Nuget packages created for the xsocketsangularJS provider, you will need to grab it here.

### How to configure and connect the provider to XSockets.NET

By injecting the xsockets provider into you 'confing' you can configure what XSockets.NET endpoint (server) to connecto to.   As shown below you see that the xsockets module ( provided ) is added as a dependency to the exampleApp , the config is very simple.   to connect/configure just call .open(url) where the url is the XSockets server.

    xsockets.provider.open(string: url)


   Full example 

    angular.module("exampleApp", ["ngRoute", "exampleControllers", "xsockets"]);

    angular.module("exampleApp").config(['$routeProvider', 'xsocketsControllerProvider',
      function ($routeProvider, xsocketsControllerProvider) {
      
      // connect to XSockets.NET hosted on "localhost"

      xsocketsControllerProvider.open("ws://" + location.host);

      $routeProvider.
          when('/goat', {
              templateUrl: 'app/partials/goat.html',
              controller: 'goatController'
          }).
        when('/foo', {
            templateUrl: 'app/partials/foo.html',
            controller: 'fooController'
        }).
          when('/bar', {
              templateUrl: 'app/partials/bar.html',
              controller: 'barController'
          }).

        otherwise({
            redirectTo: '/foo'
        });
     }]);
 `

Note that $routeProvider stuff has nothing to do at all with XSockets.NET


###Injecting / using  a XSockets.NET controller within your ngControllers

    angular.module("exampleControllers").controller("fooController",
    ["$scope", "xsocketsController",
        function ($scope, xsocketsController) {
            console.clear();
            $scope.debug = [];
            xsocketsController("foo").then(function (foo) {
                console.log("connected to the XSockets.NET controller named 'foo'");
                foo.on("echo", function(data) {
                    $scope.debug.push(data);
                });
                $scope.say = function() {
                    foo.invoke("echo", { dt: new Date() });
                };
                $scope.$on('$destroy', function (e) {
                    foo.close();
                });
            });
          

        }]);


####Using multiple XSockets.NET controllers with a ngContoller

    angular.module("exampleControllers").controller("goatController", [
    "$scope", "xsocketsController", function ($scope, xsocketsController) {

        $scope.debug = [];
        xsocketsController("beard").then(function (beard) {

            console.log("beard promise in goat resolved", beard);


            beard.on("say", function (data) {
                $scope.debug.push(data);
            });


            $scope.sayBeard = function () {
                beard.invoke("say", { dt: new Date(), src: "beard" });
            };

            $scope.$on('$destroy', function (e) {
                beard.close();
            });

        });


        xsocketsController("goat").then(function (goat) {
            goat.on("say", function (data) {
                $scope.debug.push(data);
            });


            $scope.sayGoat = function() {
                goat.invoke("say", { dt: new Date(),src:"goat" });
            };
            $scope.$on('$destroy', function (e) {
                goat.close();
            });
        });

    }
    ]);
