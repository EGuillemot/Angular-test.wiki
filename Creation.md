# Creating Angular project

## Requirement
Install [node](https://nodejs.org/en/download/)

## Basic app
Create an app : `ng new test`, accept and choose Scss (or other)

## Add Angular Material

`npm install --save @angular/material @angular/cdk @angular/animations`  

In _app.module.ts_, add :  
`import { BrowserAnimationsModule } from '@angular/platform-browser/animations';`  
`@NgModule({`  
`  ...`  
`  imports: [BrowserAnimationsModule],`  
`  ...`  
`})`  
`export class AppModule { }`

### Import component modules

Create 'custom.module.ts' in _src/app_ :  
`import { MatButtonModule, MatCheckboxModule } from '@angular/material';`  
`import { NgModule } from '@angular/core';`  
`@NgModule({`  
`  imports: [MatButtonModule, MatCheckboxModule],`  
`})`  
`export class CustomModule { }`

### Import a style
In _src/style.scss_, add :
`@import "~@angular/material/prebuilt-themes/indigo-pink.css";`

### Add gesture support
`npm install --save hammerjs`

In _src/main.ts_, add :
`import 'hammerjs';`

### Add Material icon
In _src/index.html_, add :
`<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">`