# Requirement
Install [**node**](https://nodejs.org/en/download/)

# Basic app
### Create an app
Where you want to create your app's folder :  
`ng new test` : 'Yes' to Angular routing, choose Scss

### Start the app and open in browser
In your app's folder : 
`ng serve -o`

# Add Angular Material
`npm install @angular/material @angular/cdk @angular/animations`

In _src/app/**app.module.ts**_, add :  
```typescript
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
@NgModule({
  ...
  imports: [BrowserAnimationsModule],
  ...
})
export class AppModule { }
```

## Add gesture support
`npm install --save hammerjs`

In _src/**main.ts**_, add :
```typescript
import 'hammerjs';
```

## Import component modules
In _src/**app**_, `ng g module shared`

In _src/app/shared/**shared.module.ts**_, add the **exports array**

In _src/app/**app.module.ts**_, add :
```typescript
import { SharedModule } from './shared/shared.module';
@NgModule({
  ...
  imports: [SharedModule],
  ...
})
export class AppModule { }
```

## Use Angular Material's font
In _src/**index.html**_, add :
```html
<link href="https://fonts.googleapis.com/css?family=Roboto:300,400,500" rel="stylesheet">
...
<body class="mat-typography">
  ...
</body>
```

## Add Material icon
In _src/**index.html**_, add :
```html
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
```