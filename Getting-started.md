this wiki contains a quick intruduction how to use the xsockets.controller provider for angularJS 1.x

## Installation

At the moment there is no bower, npm nor Nuget packages created for the xsocketsangularJS provider, you will need to grab it here.

### How to configure the provider

    angular.module("exampleApp", ["ngRoute", "exampleControllers", "xsockets"]);

angular.module("exampleApp").config(['$routeProvider', 'xsocketsControllerProvider',
  function ($routeProvider, xsocketsControllerProvider) {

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