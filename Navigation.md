# Navbar
## Add Angular Material modules
In _src/app/shared/**shared.module.ts**_, add :
```typescript
import { MatToolbarModule, MatIconModule, MatButtonModule, MatMenuModule } from '@angular/platform-browser/animations';
@NgModule({
  ...
  imports: [MatToolbarModule, MatIconModule, MatButtonModule, MatMenuModule],
  exports: [MatToolbarModule, MatIconModule, MatButtonModule, MatMenuModule],
  ...
})
export class SharedModule { }
```

## Create header
In _src/**app**_ : `ng g component navigation/header`

In _src/app/navigation/header/**header.component.html**_, replace all with :
```html
<mat-toolbar color="primary">
  <div fxHide.gt-xs>
      <button mat-icon-button (click)="onToggleSidenav()">
          <mat-icon>menu</mat-icon>
      </button>
  </div>
  <div>
    <button routerLink="/" mat-flat-button color="primary">
      <mat-icon>home</mat-icon> Home
    </button>
  </div>
  <div fxFlex fxLayout fxLayoutAlign="end" fxHide.xs>
      <ul fxLayout fxLayoutGap="15px" class="navigation-items">
          <li>
              <button routerLink="/article" mat-flat-button color="primary">
                <mat-icon>book</mat-icon> Articles
              </button>
          </li>
          <li>
              <button routerLink="/account" mat-flat-button color="primary">
                <mat-icon>account_circle</mat-icon> Account
              </button>
          </li>
          <li>
            <button [matMenuTriggerFor]="menu" mat-flat-button color="primary">
              <mat-icon>account_circle</mat-icon> Profile
            </button>
            <mat-menu #menu="matMenu">
              <button mat-menu-item routerLink="/account">View profile</button>
              <button mat-menu-item routerLink="/signout">Sign out</button>
            </mat-menu>
          </li>
      </ul>
  </div>
</mat-toolbar>
```

In _src/app/navigation/header/**header.component.scss**_, add :
```scss
.navigation-items{
    list-style-type: none;
}
```

## Activate sidenav.toggle
In _src/app/navigation/header/**header.component.ts**_, add :
```typescript
import { Output, EventEmitter } from '@angular/core';
...
export class HeaderComponent implements OnInit {
  @Output() public sidenavToggle = new EventEmitter();
  ...
  public onToggleSidenav = () => {
    this.sidenavToggle.emit();
  }
}
```

## Use component
In _src/app/**app.component.html**_, add :
```html
  <app-header (sidenavToggle)="sidenav.toggle()"></app-header>
```

# Sidenav
## Add Angular Material modules
In _src/app/shared/**shared.module.ts**_, add :
```typescript
import { MatSidenavModule, MatListModule } from '@angular/platform-browser/animations';
@NgModule({
  ...
  imports: [MatSidenavModule, MatListModule],
  exports: [MatSidenavModule, MatListModule],
  ...
})
export class SharedModule { }
```

## Add sidenav, styling
In _src/app/**app.component.html**_, replace all with :
```html
<mat-sidenav-container>
  <mat-sidenav #sidenav role="navigation">
    <app-sidenav-list (sidenavClose)="sidenav.close()"></app-sidenav-list>
  </mat-sidenav>
  <mat-sidenav-content>
    <app-header (sidenavToggle)="sidenav.toggle()"></app-header>
    <app-layout>
      <router-outlet></router-outlet>
    </app-layout>
  </mat-sidenav-content>
</mat-sidenav-container>
```

In _src/app/**app.component.scss**_, add :
```scss
mat-sidenav-container, mat-sidenav-content, mat-sidenav {
  height: 100%;
}
mat-sidenav {
  width: 250px;
}
```

In _src/**style.scss**_, add :
```scss
html, body {
    margin: 0;
    height: 100%;
}
```

## Create sidenav-list
In _src/**app**_ : `ng g component navigation/sidenav-list`

In _src/app/navigation/sidenav-list/**sidenav-list.component.html**_, replace all with :
```html
<mat-nav-list>
  <a mat-list-item routerLink="/" (click)="onSidenavClose()">
    <mat-icon>home</mat-icon>
    <span class="nav-caption">Home</span>
  </a>
  <a mat-list-item routerLink="/article" (click)="onSidenavClose()">
    <mat-icon>book</mat-icon>
    <span class="nav-caption">Article</span>
  </a>
  <a mat-list-item [matMenuTriggerFor]="menu">
    <mat-icon>account_circle</mat-icon>
    <span class="nav-caption">Account</span>
  </a>
  <mat-menu #menu="matMenu">
    <button mat-menu-item routerLink="/account" (click)="onSidenavClose()">View profile</button>
    <button mat-menu-item routerLink="/signout" (click)="onSidenavClose()">Sign out</button>
  </mat-menu>
</mat-nav-list>
```

In _src/app/navigation/sidenav-list/**sidenav-list.component.scss**_, add :
```scss
.nav-caption{
  display: inline-block;
  padding-left: 6px;
}
```

## Add sidenav.close
In _src/app/navigation/sidenav-list/**sidenav-list.component.ts**_, add :
```typescript
import { Output, EventEmitter } from '@angular/core';
...
export class SidenavListComponent implements OnInit {
  @Output() public sidenavClose = new EventEmitter();
  ...
  public onSidenavClose = () => {
    this.sidenavClose.emit();
  }
}
```