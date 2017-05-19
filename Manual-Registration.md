## Manual Resource Loading

Automatic scanning for RESTResources can be disabled, and resources manually registered. This can be useful for unit testing, or just if you desire manual registration.

This mode is enabled by setting Config.AutoLoadRestResources to false, and callling RESTServer.AddResource() for each RESTResource in the application.

### Example

         Interspecific.Server.Config restServerConfig = new Interspecific.Server.Config {
            Protocol = "http",
            Host = "+",
            Port = "9995",
            MaxThreads = 5,
            AutoLoadRestResources = false,  // don't magically search for RESTResource classes
            ServerHeader = "TestServer/1.0"
         };
         _host = new RESTServer( restServerConfig );
         
         // Order of calls does not matter. These will be sorted by priority when
         // Start() is called.
         _host.AddResource( new MyRESTResource() );
         _host.AddResource( new MyOtherRESTResource() );
         _host.Start();
