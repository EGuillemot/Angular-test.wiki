# Creating Angular project

### Basic setup
[aze](azeazeaze)
Install [node](https://nodejs.org/en/download/)  
Create an app : `ng new test`, accept and choose Scss (or other)

### Add Angular Material
`npm install --save @angular/material @angular/cdk @angular/animations`  
Add in _app.module.ts_ :  
`import {BrowserAnimationsModule} from '@angular/platform-browser/animations';`  
`@NgModule({`  
`  ...`  
`  imports: [BrowserAnimationsModule],`  
`  ...`  
`})`  
`export class PizzaPartyAppModule { }`

**Import component modules**

import {MatButtonModule, MatCheckboxModule} from '@angular/material';
@NgModule({
  ...
  imports: [MatButtonModule, MatCheckboxModule],
  ...
})
export class PizzaPartyAppModule { }