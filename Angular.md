# Welcome to the AngularCraft wiki!

### Angular Decorators: 

Decorators: A decorator is a function that adds metadata to a class, its members, or its method arguments. A decorator is just a function that gives you access to the target that needs to be decorated. There are four type of decorators all of them arem mentioned below:

**Types of Decorators:**

* Class decorators like @Component, @NgModule
* Property decorators like @Input and @Output
* Method decorators like @HostListener
* Parameter decorators like @Injectable

**Features of Decorators:**

* Decorators are predefined in AngularJs.
* Decorators are used by TypeScript compiler.
* Decorators are used to attach metadata to a class,objects and method.

## LifeCycle methods: 

`export class PeekABooDirective implements OnInit {}`

ngOnChanges(): Called before ngOnInit() (if the component has bound inputs) and whenever one or more data-bound input properties change.


this is called before ngOninit()[If components has bounded with inputs and input properties changes ]

* ngOnInit(): Called after the first ngOnChanges()[ even ngOnInit() will called without  ngOnChanges also]

* ngDoCheck()
* ngAfterContentInit()
* ngAfterContentChecked()	
* ngAfterViewInit()
* ngAfterViewChecked()
* ngDestroy()











