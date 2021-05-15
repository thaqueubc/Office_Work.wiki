## Workflow
   * Database First 
     * We design our tables
     * EF generates domain classes
   * Code First
     * We design our classes
     * EF generates database tables
   * Model First
     * We create a UML diagram
     * EF generates domain classes and tables

## Middleware:
   - In MVC application, when we send a request from browser to server, it directly goes to the controller, then all the processing happen inside the controller and we get the response back as a view on the browser. But, before hitting to the controllers, the request has to pass through some components, these components are knowns as **HTTP Pipeline**.
    
   ![middleware](https://github.com/thaqueubc/Office_Work/blob/main/images/middleware1.jpg)
   - ASP.NET core create an HTTP application pipeline that process the request. so, **HTTP Pipeline** is responsible to handle all request and response for that application.
   - **HTTP Pipeline**  is configured in **Configure** method of **startup.cs** file.
   - **Middleware** is a component of the **HTTP Pipeline**. In an asp.net application we use multiple middleware and these middleware has access to all request and response.
   - Basic workflow of middleware: the sequence of middleware is important.
      ![middleware](https://github.com/thaqueubc/Office_Work/blob/main/images/middleware2.png)
   - **app.Use()** : app.Use() middleware is used to add a new middleware in the request pipeline.
   - **next()**: Pass the request from a middleware to the next one.
   - **app.UseRouting()**: Map the Url to a particular resource.
 
## Delegate:
   - Basic structure for a Delegate
     ![delegate](https://github.com/thaqueubc/Office_Work/blob/main/images/delegate.JPG)
   - There are three steps involved while working with delegates:
     - Declare a delegate
        ![delegate](https://github.com/thaqueubc/Office_Work/blob/main/images/delegate-1.JPG)
     - Set a target method
       ![delegate](https://github.com/thaqueubc/Office_Work/blob/main/images/delegate-2.JPG)
     - Invoke a delegate
        ![delegate](https://github.com/thaqueubc/Office_Work/blob/main/images/delegate-3.JPG)