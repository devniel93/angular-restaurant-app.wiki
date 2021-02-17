## Module 04 - Angular and Client-Server Communication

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

### Building and Deployment 


