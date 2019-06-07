# Requirement
Install [node](https://nodejs.org/en/download/)

# Basic app
Create an app : `ng new test`, say 'Yes' to Angular routing and choose Scss (or other)

Start the app : `ng serve -o`

# Add Angular Material
`npm install --save @angular/material @angular/cdk @angular/animations`  

In _app.module.ts_, add :  
`import { BrowserAnimationsModule } from '@angular/platform-browser/animations';`  
`@NgModule({`  
`  ...`  
`  imports: [BrowserAnimationsModule],`  
`  ...`  
`})`  
`export class AppModule { }`

## Import component modules
In _src/app_, `ng g module shared`

In _shared.module.ts_, add the exports array

In _app.module.ts_, add :  
`import { SharedModule } from './shared/shared.module';`  
`@NgModule({`  
`  ...`  
`  imports: [SharedModule],`  
`  ...`  
`})`  
`export class AppModule { }` 

## Import a style
In _src/style.scss_, add :
`@import "~@angular/material/prebuilt-themes/indigo-pink.css";`

## Use Angular Material's font
In _src/index.html_, add :  
`<link href="https://fonts.googleapis.com/css?family=Roboto:300,400,500" rel="stylesheet">`

## Add gesture support
`npm install --save hammerjs`

In _src/main.ts_, add :
`import 'hammerjs';`

## Add Material icon
In _src/index.html_, add :
`<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">`