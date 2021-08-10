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
    - Comment : <b>Ctrl+K+U</b>
    - Uncomment : <b>Ctrl+K+C</b>
## Meta-Data:
   - The information that tells how the pieces of your application fit together and what other files and libraries the application requires is called metadata.

## Add Route:
   - To add a route, we need to add AppRoutingModule by using 
     - <b> ng generate module app-routing --flat --module=app </b>
   - Step 1: Add route to the app-routing.module.ts file.

     ![router](https://github.com/thaqueubc/Office_Work/blob/main/images/angular1.jpg)
   - Step 2: Add <b>navigation Link (routerLink)</b> and <b>router-outlet</b> in <b>app.component.html</b> file.

     ![router](https://github.com/thaqueubc/Office_Work/blob/main/images/angular2.jpg)