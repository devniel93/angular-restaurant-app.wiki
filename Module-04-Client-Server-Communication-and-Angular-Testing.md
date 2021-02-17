## Module 04 - Client Server Communication and Angular Testing

### Client-Server Communication

* Network operations cause unexpected delays
* Need to write applicacion with asynchronous communication, because data is not instantaneously available.
* HTTP is a client-server communication protocol, wich allows send and retrieve data in specific formats like XML or JSON.
* To setup a simple web server that support REST API, we can use json-server
    * Install json-server
`npm install json-server -g`

    * To run the light web server in http://localhost:3000
`json-server --watch db.json`

***

### Angular and HTTP

* Angular HTTP Client
    * Modern browsers support two different APIs for making HTTP requests: XMLHttpRequest (XHR), or the fetch() API
    * Angular supports communication with servers using the HTTP protocol via the browser’s API with the HttpClientModule
    * Operate in asynchronous way.
    * Always delegate data access to a supporting service class (component makes use of the services)
    * Using the HttpClientModule
         1. Import in app.module.ts
         ```javascript
         import { HttpClientModule } from '@angular/common/http';
         . . .
         @NgModule({  
         . . . 
          imports: [ 
          . . . 
            HttpClientModule 
          ],  
         ```
         2. Create a niew file baseurl.ts with the URL of the server
         ```javascript
         export const baseURL = 'http://localhost:3000/';
         ```
         3. Open AppModule, import baseURL and update the AppModule's  providers property of the @NgModule decorator 
         ```javascript
         import { baseURL } from './shared/baseurl';
         . . .
         providers: [
         . . .
           {provide: 'BaseURL', useValue: baseURL}
         ]
         ```      
         4. Open a service component and inject the HttpClient 
         ```javascript
         import { HttpClient } from '@angular/common/http';
         import { baseURL } from '../shared/baseurl';
         . . .
         constructor(private http: HttpClient) { }

         getDishes(): Observable<Dish[]> {
            return this.http.get<Dish[]>(baseURL + 'dishes');
         }
         ```      
    * Error Handling
        * Error handling done through catch()
         ```javascript
         http.get(<URL>)
             .pipe(catchError( . . . ))
         ```
        * Process the error in the service and return an error message string to the component through Observable’s throwError() method 
        * Component that subscribes should then decide how to handle error
         ```javascript
         .subscribe(data => . . .,
            error => . . . );
         ```
    * REST 
        * A style of software architecture for distributed hypermedia systems such as the WWW
        * Use HTTP methods explicitly
        * Be stateless
        * Expose directory structure-like URIs
        * Transfer using XML, JavaScript Object Notation (JSON), or both
        <img src="https://github.com/devniel93/angular-restaurant-app/blob/master/src/assets/wiki/REST-concepts.png" align="center" width="500" height="300">

### Testing Angular Applications  
* Angular was built from the ground-up to facilitate testing
    * Modular implementation with components, services and providers
    * Dependency injection
* Test-Driven Development
    * Write an automated test case defining the desired	functionality
    * Write application code to pass the test
    * Refactor the code to meet	coding standards
* Unit Testing
    * Testing individual units of code to verifying if the component logic is implemented correctly
    * Isolating	the unit under test from other dependencies is important
        * Dependency injection enables	to inject mock dependencies
        * Clear	separation in Angular between the DOM and logic
* Jasmine Framework Testing
    * Behavior driven development framework for JavaScript
        * Use “describe” function to group our tests
        * Use “it” function to define individual tests
* Karma
    * JavaScript based command	line tool (NodeJS application)
        * Spawns a web server to load the application’s source code
        * Executes tests in the browser
* Set up Project for Running a Single Test
    * To run a single test on a specific component, update the test.ts file in the project root
    ```javascript
    const context = require.context('./', true, /menu\.component\.spec\.ts$/);
    ```
    * Start up the test using the Angular CLI. Karma will open  a browser and run the tests and show number of errors on the console <br/>
    `ng test`
    * Update the unit tests. (In this example is menu.component.spec.ts)
    ```javascript
    it('dishes items should be 4', () => {
       expect(component.dishes.length).toBe(4);
       expect(component.dishes[1].name).toBe('Zucchipakoda');
       expect(component.dishes[3].featured).toBeFalsy();
    });
    ```

* End-to-End Testing
    * Covers large group of module interactions
    * Use of Protractor
        * Node program that enables running of end-to-end tests
        * Running tests in a browser and interacting with it like a real user
        * Uses WebDriver to control browsers to carry out the tests with Selenium browser automation framework        
        * Uses Jasmine for expressing the test syntax
        <img src="https://github.com/devniel93/angular-restaurant-app/blob/master/src/assets/wiki/testing-strategies.png" align="center" width="600" height="400">


   