## Fundamental Concepts:
## VC Code shortcuts:
   - Open VS Code: 
     - Go to the root directory of the application
     - Open Command Prompt, type <b>code .</b> and press enter.
   - Run application into VS code Terminal:
    - Open Command Prompt using VS Code terminal
    - Write <b>ng serve --open</b>
  - Stop application:
    - Press <b>Ctrl + C twice</b>
  - Comment/Uncomment a block of code in VS Code using keyboard
    - Comment/UnComment : <b>Ctrl+/</b>
    
## Meta-Data:
   - The information that tells how the pieces of your application fit together and what other files and libraries the application requires is called metadata.

## Add Route:
   - To add a route, we need to add AppRoutingModule by using 
     - <b> ng generate module app-routing --flat --module=app </b>
   - Step 1: Add route to the app-routing.module.ts file.

     ![router](https://github.com/thaqueubc/Office_Work/blob/main/images/angular1.jpg)
   - Step 2: Add <b>navigation Link (routerLink)</b> and <b>router-outlet</b> in <b>app.component.html</b> file.

     ![router](https://github.com/thaqueubc/Office_Work/blob/main/images/angular2.jpg)

# Add Material-Ui
  ## AngularMaterial

Add angular material by using the commands listed at [AngularMaterial](https://material.angular.io/)

```console
ng add @angular/material
```

Note: It is time-consuming to always have to add in the components you want to use if you are planning on using many components.  An option to including it as you go, is to create your own module which wraps the list of AngularMaterial modules.  This file "imports" most of the modules but it doesn't export all of them. If you find that you are missing the ability to use a particular component ensure that it is both imported and exported in this master file.  

**Step 1:** Create a new file called "material.module.ts" in the root of your application.   Copy in the contents from: [Master component file](https://github.com/thaqueubc/Office_Work/wiki/Material-ui-master-file)

**Step 2:** Import the component into app.module.ts

```javascript
...
import {AngularMaterialModule} from './material.module';
@NgModule({
  declarations: [
    AppComponent,
    HeroesComponent, HeroDetailComponent,
    MessagesComponent,
    DashboardComponent,
    LoginComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    FormsModule,
    BrowserAnimationsModule,
    AngularMaterialModule
  ],
...
```

## Observable: 
   - Observable is a sequence of data that is emitted over a period of time.
   - Observable is used frequently in Async operation, eg. Http, Routing, Event handling.
   - In order to listen and track changes in observable, we need to use <b>Observer.</b> Observer has three methods
     - Next()
     - Error()
     - Complete()

## Add Service with an Observable: 
   - Need to create a service, then implement Observable. Inside of the component, subscribe that service and get the change events automatically.
    ![service](https://github.com/thaqueubc/Office_Work/blob/main/images/angular-services.jpg)

## Angular Form using Material:
   - Add build-in validation for forms.
     ![form](https://github.com/thaqueubc/Office_Work/blob/main/images/Angular%20form%20error.jpg)

## Type Casting to Titlecase:
   ![type-casting](https://github.com/thaqueubc/Office_Work/blob/main/images/angular-typeCasting.jpg)

## How to deploy angular project in IIS:
   ![deployment](https://github.com/thaqueubc/Office_Work/blob/main/images/angularBuild.jpg)
