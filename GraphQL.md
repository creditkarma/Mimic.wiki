**GraphQL** is a query language for APIs and a runtime for fulfilling those queries with your existing data. It gives clients the power to ask for exactly what they need and nothing more.

### Add New Service
In order to add new GraphQL service, navigate to Thrift in navigation menu and click "Add" button on the page or click File>"New Service" in the main menu.

**GraphQL** - is the first step, that allows you to navigate and specify GraphQL files and folders with schema definition. If you specify multiple files or folders, Mimic will recursively find and combined schema from all of them.

**Alias** - defaults to service name, but you can specify anything else, it can be changed later

**Port** - port for the service to listen on. You can have multiple services defined with the same port

### Add Response
If no response is specified, Mimic will generate random response that will match GraphQL service definition. If you need to specify one yourself, just navigate to service details page and click "Add" button underneath "Responses" table.

**Schema** - choose root schema for service response

**Data** - specify response data and switch, that allows you to use either:

* Text field with built-in JSON and GraphQL validations
* Tree-view, that provides a convenient way to build complex responses. By clicking on any node it will display a dropdown with all actions available