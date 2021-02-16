## Module 03 - Angular Forms, Promise and RxJS

### Angular Template-driven Forms
* Forms often used in websites and web applications for login or submit information.
* Angular Forms support 
    * Two-way data binding.
    * Change tracking
    * Form validation and error handling
* Angular Template-drive Forms make use of Angular template sintax to construc a form using the form elements
* Angular two-way data binding makes it straightforward to work with forms
    * Define a JavaScript object in your class
    * Use ngModel directive on form fields
* Angular Form Validation
    * Turn off HTML5 form validation. Angular takes responsability for validation.
```javascript
<form novalidate #loginForm="ngForm" (ngSubmit)="onSubmit()">
...
   <input matInput placeholder="Username" type="text" [(ngModel)]="user.username" name="username" #username="ngModel" required>        
. . .
   <input matInput placeholder="Password" type="password" [(ngModel)]="user.password" name="password" #password="ngModel" required>
```


### Angular Reactive Forms

### Angular and Promise 

### Angular and RxJS