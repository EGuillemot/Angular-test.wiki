# Responsive
[Based on this article](https://code-maze.com/get-started-angular-material/)

## Flex Layout
`npm install @angular/flex-layout`

In _src/app/**app.module.ts**_, add :
```typescript
import { FlexLayoutModule } from '@angular/flex-layout';
@NgModule({
  ...
  imports: [FlexLayoutModule],
  ...
})
export class AppModule { }
```

## Layout
In _src/**app**_, `ng g component layout`

In _src/app/layout/**layout.component.html**_, replace all with :
```html
<div fxLayout="row wrap" fxLayoutAlign="center center" class="layout-wrapper">
  <div fxFlex="90%" fxFlex.lt-md="100%" class="flex-wrapper">
      <ng-content></ng-content>
  </div>
</div>
```

In _src/app/layout/**layout.component.scss**_, add :
```scss
.layout-wrapper{
    height: 100%;
}
.flex-wrapper{
    height: 100%;
}
```

In _src/app/**app.component.html**_, add the following around `<router-outlet>` :
```html
<app-layout>
  <router-outlet></router-outlet>
</app-layout>
```