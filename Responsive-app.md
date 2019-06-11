# Responsive
[Based on this article](https://code-maze.com/get-started-angular-material/)

## Flex Layout
`npm install –-save @angular/flex-layout`

In _app.module.ts_, add :  
`import { FlexLayoutModule } from '@angular/flex-layout';`  
`@NgModule({`  
`  ...`  
`  imports: [FlexLayoutModule],`  
`  ...`  
`})`  
`export class AppModule { }`

## Layout
In _src/app_, `ng g component layout`

In _layout.component.html_, replace all with :  
`<div fxLayout="row wrap" fxLayoutAlign="center center" class="layout-wrapper">`  
`  <div fxFlex="90%" fxFlex.lt-md="100%" class="flex-wrapper">`  
`      <ng-content></ng-content>`  
`  </div>`  
`</div>`

In _layout.component.scss_, add :  
`.layout-wrapper{`  
`    height: 100%;`  
`}`  
`.flex-wrapper{`  
`    height: 100%;`  
`}`

In _app.component.html_, add the following around <router-outlet> :  
`<app-layout>`  
`  <router-outlet></router-outlet>`  
`</app-layout>`