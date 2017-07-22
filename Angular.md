# Angular

Here's a rundown of the Angular features used in this project.

## Components
Components are the main building blocks of an angular app. The main component file is a TypeScript class marked with the `@Component{ ... }` decorator. A component can also have an html file (to hold the template) and a css file (to hold the styles to apply to the template).

This app is composed of the following components:
 - **HeaderComponent** - This displays the app name at the top of the page.
 - **BookListComponent** - This displays a listing of all the books in either a list/grid view.
 - **BookDetailComponent** - This displays the details of a particular book (its rating, price, comments on it etc.).

### Data Binding
They are many ways to set up a connection between the data in the component's class file (the model) and its template (the view).
 - **String Interpolation** - This uses the `{{ }}` syntax to output the result of evaluating any TypeScript expression in the template. This is used throughout the project to output data in the template.
 - **Property Binding** - This uses the `[]` syntax to bind any TypeScript expression within quotes to the property of a DOM element, directive etc. Examples: 

        [ngClass]="{'active': view === 'list'}" // from the BookListComponent
        [routerLink]="['/books', book.product.skuId]`" // from the BookListComponent
        [src]="'image.jpg'"// alternative if you're binding a string literal: src="image.jpg"

 - **Event Binding** - This uses the `()` syntax to run any TypeScript statement (typically a method in your component class) when an event is fired. Example: 

        (click)="switchToListView()" // from the BookListComponent

 - **Two-Way Binding** - This uses the `[(ngModel)]="variable"` (the football in a box) syntax. This is typically used with form controls so that any change in the input on the UI is instantly seen in the model and vice versa (and so requires the import of the *FormsModule* to work). There is no example of two-way binding in this project.

## Directives

## Routing

## Services

## Pipes

