## Creating Interspecific REST resources

Creating and running a server

         using Interspecific.Server;
         // A basic configuration with autodetection of [RESTResource]s

         Interspecific.Server.Config config = new Interspecific.Server.Config {
            Protocol = "http",
            Host = "localhost",
            Port = "8001",
            WebRoot = Path.GetFullPath( staticroot ),
            MaxThreads = 20,
            AutoLoadRestResources = true
         };

         RESTServer host = new RESTServer( config );

         Trace.TraceInformation( "Starting server on '{0}'", host.BaseUrl );
         host.Start();
         Console.ReadLine();
         host.Stop();

RESTResource-derived classes are automatically located and loaded. You can also load them manually using [[Manual Registration|Manual Registration]].

## RESTHandler

The trivial RESTHandler is trivial:

    // Autodetection will only find sealed classes, for reasons that
    // probably made sense at the time.
    public sealed class ThingResource : RESTResource
    {
      [RESTRoute(Method = HttpMethod.POST, 
                 PathInfo = @"^/data$",
                 Priority = 2001)]
      public void PostData( HttpListenerContext ctx )
      {
         // Handle POST here. For example, with Newtonsoft.Json
         BodyData thing = ParseJsonBodyWithJsonSerializer<BodyData>( ctx );
         ResponseData response = _GetResponse( thing );
         SendJsonResponseWithJsonSerializer( ctx, response );
      }
    }

* Query parameters are not matched (anything after ? is ignored and available in ctx.Request.QueryString)
* Higher `Priority` items match first. Otherwise the order is not guaranteed.

Interspecific also supplies the value of regular expression named match groups as an additional 
parameter, making it easy to implement a full REST CRUD interface:

    public sealed class ThingResource2 : RESTResource
    {
      [RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/thing$")]
      public void GetAllThings( HttpListenerContext ctx, Match match )
      {
         SendJsonResponse( ctx, _GetAllThings() );
      }

      // Get a specific thing by index/id

      [RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/thing/(?<index>.+)")]
      public void GetThing( HttpListenerContext ctx, Match match )
      {
         string index = match.Groups["index"].Value;
         SendJsonResponse( ctx, _GetOneThing( index ) );
      }

      // Cast a parameter to a specific type
      [RESTRoute(Method = HttpMethod.GET, PathInfo = @"^/thing/(?<category.+)/(?<index>.+)")]
      public void GetThing( HttpListenerContext ctx, Match match )
      {
         // Match extension function throws RESTArgumentException if not found
         string category = match.GetValue("index");
         int index = match.GetValue<int>("index");
         SendJsonResponse( ctx, _GetOneThing( category, index ) );
      }

      // Pattern for a create/update/store depends on the REST style.

      [RESTRoute(Method = HttpMethod.POST, PathInfo = @"^/thing/(?<index>.+)"]
      public void GetAnotherThing( HttpListenerContext ctx, Match match )
      {
         string index = match.Groups["index"].Value;
         Thing thing = ParseJsonBody( ctx );
         _SaveThing( index, thing ); // or however you do it

         // Send empty response
         ctx.Response.SendChunked = false; 
         ctx.Response.ContentLength64 = 0;
         ctx.Response.OutputStream.Close();
         ctx.Response.Close();
      }

Benefits: 

* You don't have to enter your regular expression twice
* Compiled Regex is reused for performance
* Matches are supplied for your convenience
* Match.GetValue extension function unescapes url parameters

Implementation of SendJsonResponse and ParseJsonBody are left as a trivial 
exercise to the student. :)

## Query Parameter Extensions

The HttpListenerRequest extensions provides methods that do automatic casting of parameters, and
throw RESTArgumentException if required parameters are missing.

      [RESTRoute(Method = HttpMethod.POST, PathInfo = @"^/query$"]
      public void DoAQuery( HttpListenerContext ctx, Match match )
      {
         // Throws RESTArgumentException if "category" is not provided
         string requiredCategory = ctx.Request.GetQueryString("category");

         // returns -1 if "index" is not provided, but throws if "index" is "banana"
         int optionalIndex = ctx.Request.GetQueryParameter<int>("index", -1);

         // Do something exciting here with category and index 
         ...

