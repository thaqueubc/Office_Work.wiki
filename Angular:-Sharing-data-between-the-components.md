## Sharing Data between the component:
   There are few ways to communicate between the components. Some of those are:
   - Using Services
   - Using Input and Output decorators
   - Using ViewChild

### @Input() decorator
   - A good example of sharing data using @Input() is explained below,
       ![input](https://github.com/thaqueubc/Office_Work/blob/main/images/angular_input.jpg)
   - Input is represented with **Square Bracket[]**. That means, in html, we use ***[value passed as an input to the child component]***.
   - Input values are initialized in **ngOnInIt()**, not in the **constructor()**. This is important to remember.

### @Output() decorator
   - A good example of sharing data using @Output() is explained below,
       ![input](https://github.com/thaqueubc/Office_Work/blob/main/images/angular_output.jpg)
   - Output is represented with **Parenthesis ()**. That means, in html, we use ***(value emitted from the child component)***.
   - We can combine Input and Output together with **[()]**, that means we can ***[(send Input and get output with the same variable)]***

### Template Reference
    - Syntax : **#templateName**