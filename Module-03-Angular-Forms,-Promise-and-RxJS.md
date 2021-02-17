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
. . .
   <input matInput placeholder="Username" type="text" 
     [(ngModel)]="user.username" name="username" 
     #username="ngModel" required>        
. . .
   <input matInput placeholder="Password" type="password" 
     [(ngModel)]="user.password" name="password" 
     #password="ngModel" required>
. . .
```

* Templates variables set to ngForm and ngModel gives reference to Angular directive. Use this template for control states such as dirti, valid, errors.

<img src="https://github.com/devniel93/angular-restaurant-app/blob/master/src/assets/wiki/states-valid-error.png" align="center"  width="500" height="200">

* Handling errors
```javascript
  <mat-form-field>
        <input matInput placeholder="Username" type="text" 
          [(ngModel)]="user.username" name="username"  #username="ngModel" required>
        <mat-error *ngIf="username.errors?.required">Username is required</mat-error>
  </mat-form-field>
  <mat-form-field>
        <input matInput placeholder="Password" type="password" 
          [(ngModel)]="user.password" name="password" #password="ngModel" required>
        <mat-error *ngIf="password.errors?.required">Password is required</mat-error>
  </mat-form-field>
  . . .
  <button type="submit" mat-button class="background-primary text-floral-white" 
     [disabled]="loginForm.form.invalid">Login</button>
```

***

### Angular Reactive Forms
* Explict management of data flowing between an non-UI data model and UI-oriented form model.
    * Create a tree of Angular form control objectos in the component class and bind them to native form control elements in the template.
    * Component class has immediate access to data model and the form control structure. Push data model values to form and pull user-changed values.    
    * Makes easier to unit test because assured that the data is consistent and predictable when requested.

* Form Builder with Validators
    * Validator should be imported from @angular/forms
```javascript
import { ReactiveFormsModule } from '@angular/forms';
. . .
@NgModule({
. . .
  imports: [
    . . .,
    ReactiveFormsModule
  ],
```
* Use FormBuilder to construct the reactive form
```javascript
this.feedbackForm = this.fb.group({
      firstname: ['', Validators.required ],
      lastname: ['', Validators.required ],
      telnum: ['', Validators.required ],
      email: ['', Validators.required ],
      agree: false,
      contacttype: 'None',
      message: ''
    });
```

* Inspect Form Control Properties
    * Can be inspect any value within a form control and its property as follows
```javascript
<input matInput formControlName="firstname" placeholder="First Name" type="text" required>
   <mat-error *ngIf="feedbackForm.get('firstname').hasError('required') && feedbackForm.get('firstname').touched">First name is required</mat-error>
</mat-form-field>
```

<img src="https://github.com/devniel93/angular-restaurant-app/blob/master/src/assets/wiki/form-control-properties.png" align="center" width="500" height="200">

***

### Angular and Promises
* Promise is a mechanism that supports asynchronous computation
* Represents a value that may be available now,	or in the future, or never
* Solves the callback hell (heavily nested callback code) problem

<img src="https://github.com/devniel93/angular-restaurant-app/blob/master/src/assets/wiki/promise-example.png" align="center" width="600" height="400">

***

### Angular and RxJS

* Based in the Observer Pattern
    * Managed by Streams, can be Lazy or Cold until some observer does a .subscribe()
    * Observable (subject) tracks observers
    * Observable notifies observers of state changes 
<img src="https://github.com/devniel93/angular-restaurant-app/blob/master/src/assets/wiki/observer-patern.png" align="center" width="300" height="150">

* Reactive Programming
    * Propagation of change through the application
    * Built around Streams

* RxJS
    * Library for composing asynchronous and event-based programs by using observable sequences
    * One core type: the Observable
    * Satellite types: Observer, Schedulers, Subjects
    * Operators inspired by Array#extras (map, filter, reduce, every, etc)
    * Allow handling asynchronous events as collections

<img src="https://github.com/devniel93/angular-restaurant-app/blob/master/src/assets/wiki/angular-and-rxjs.png" align="center" width="600" height="400">


    

