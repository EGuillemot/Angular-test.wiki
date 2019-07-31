# Integrate Firebase to the application
## In Firebase
Create a project in Firebase and click on '_Add an application_' and '_Web_'

## In the application
`npm install firebase`

In _src/app/app.component.ts_, add :  
`import * as firebase from 'firebase';`  
`...`  
`export class AppComponent {`  
`  ...`  
`  constructor() {`  
`    const config = {`  
`      apiKey: "AIzaSyCwAnp9738bJ8lsDO-P6tGwFRbAypLEba4",`  
`      authDomain: "angular-test-40e2b.firebaseapp.com",`  
`      databaseURL: "https://angular-test-40e2b.firebaseio.com",`  
`      projectId: "angular-test-40e2b",`  
`      storageBucket: "angular-test-40e2b.appspot.com",`  
`      messagingSenderId: "424158019188",`  
`      appId: "1:424158019188:web:a95d112daf9d297e"`  
`    };`  
`    firebase.initializeApp(config);`  
`  }`  
`}`

DID RUN `npm audit` and `npm audit fix`

# Activate authentication
## In Firebase
Activate authentification on Firebase and choose mail/password connexion mode

## Create service
`ng g s services/auth/auth`

In _src/app/services/auth/auth.service.ts_, add :  
`...`  
`import * as firebase from 'firebase';`  
`...`  
`export class AuthService {`  
`  ...`  
`  createNewUser(email: string, password: string) {`  
`    return new Promise(`  
`      (resolve, reject) => {`  
`        firebase.auth().createUserWithEmailAndPassword(email, password).then(`  
`          () => {`  
`            resolve();`  
`          },`  
`          (error) => {`  
`            reject(error);`  
`          }`  
`        );`  
`      }`  
`    );`  
`  }`  
`  signInUser(email: string, password: string) {`  
`    return new Promise(`  
`      (resolve, reject) => {`  
`        firebase.auth().signInWithEmailAndPassword(email, password).then(`  
`          () => {`  
`            resolve();`  
`          },`  
`          (error) => {`  
`            reject(error);`  
`          }`  
`        );`  
`      }`  
`    );`  
`  }`  
`  signOutUser() {`  
`    firebase.auth().signOut();`  
`  }`  
`}`  

## Create components
In _src/app/app.module.ts_, add :  
`...`  
`import { ReactiveFormsModule } from '@angular/forms';`  
`...`  
`@NgModule({`  
`  ...`  
`  imports: [`  
`    ...`  
`    ReactiveFormsModule`  
`  ],`  
`  ...`  
`})`  
`export class AppModule { }`

### Signup
`ng g c auth/signup`

In _src/app/auth/signup/signup.component.ts_, add :  
`...`  
`import { FormBuilder, FormGroup, Validators } from '@angular/forms';`  
`import { Router } from '@angular/router';`  
`import { AuthService } from '../../services/auth/auth.service';`  
`...`  
`export class SignupComponent implements OnInit {`  
`  signupForm: FormGroup;`  
`  errorMessage: string;`  
`  constructor(private formBuilder: FormBuilder,`  
`    private authService: AuthService,`  
`    private router: Router) { }`  
`  ngOnInit() {`  
`    this.initForm();`  
`  }`  
`  initForm() {`  
`    this.signupForm = this.formBuilder.group({`  
`      email: ['', [Validators.required, Validators.email]],`  
`      password: ['', [Validators.required, Validators.pattern(/[0-9a-zA-Z]{6,}/)]]`  
`    });`  
`  }`  
`  onSubmit() {`  
`    const email = this.signupForm.get('email').value;`  
`    const password = this.signupForm.get('password').value;`  
`    this.authService.createNewUser(email, password).then(`  
`      () => {`  
`        this.router.navigate(['/']);`  
`      },`  
`      (error) => {`  
`        this.errorMessage = error;`  
`      }`  
`    );`  
`  }`  
`}`

In _src/app/auth/signup/signup.component.html_, replace all by :  
`<div class="row">`  
`  <div class="col-sm-8 col-sm-offset-2">`  
`    <h2>Créer un compte</h2>`  
`    <form [formGroup]="signupForm" (ngSubmit)="onSubmit()">`  
`      <div class="form-group">`  
`        <label for="email">Adresse mail</label>`  
`        <input type="text"`  
`               id="email"`  
`               class="form-control"`  
`               formControlName="email">`  
`      </div>`  
`      <div class="form-group">`  
`        <label for="password">Mot de passe</label>`  
`        <input type="password"`  
`               id="password"`  
`               class="form-control"`  
`               formControlName="password">`  
`      </div>`  
`      <button class="btn btn-primary"`  
`              type="submit"`  
`              [disabled]="signupForm.invalid">Créer mon compte</button>`  
`    </form>`  
`    <p class="text-danger">{{ errorMessage }}</p>`  
`  </div>`  
`</div>`

### Signin
`ng g c auth/signin`

In _src/app/auth/signin/signin.component.ts_, add :  
`...`  
`import { FormBuilder, FormGroup, Validators } from '@angular/forms';`  
`import { Router } from '@angular/router';`  
`import { AuthService } from '../../services/auth/auth.service';`  
`...`  
`export class SigninComponent implements OnInit {`  
`  signinForm: FormGroup;`  
`  errorMessage: string;`  
`  constructor(private formBuilder: FormBuilder,`  
`    private authService: AuthService,`  
`    private router: Router) { }`  
`  ngOnInit() {`  
`    this.initForm();`  
`  }`  
`  initForm() {`  
`    this.signinForm = this.formBuilder.group({`  
`      email: ['', [Validators.required, Validators.email]],`  
`      password: ['', [Validators.required, Validators.pattern(/[0-9a-zA-Z]{6,}/)]]`  
`    });`  
`  }`  
`  onSubmit() {`  
`    const email = this.signinForm.get('email').value;`  
`    const password = this.signinForm.get('password').value;`  
`    this.authService.signInUser(email, password).then(`  
`      () => {`  
`        this.router.navigate(['/']);`  
`      },`  
`      (error) => {`  
`        this.errorMessage = error;`  
`      }`  
`    );`  
`  }`  
`}`

In _src/app/auth/signin/signin.component.html_, replace all by :  
`<div class="row">`  
`  <div class="col-sm-8 col-sm-offset-2">`  
`    <h2>Connexion</h2>`  
`    <form [formGroup]="signinForm" (ngSubmit)="onSubmit()">`  
`      <div class="form-group">`  
`        <label for="email">Adresse mail</label>`  
`        <input type="text"`  
`               id="email"`  
`               class="form-control"`  
`               formControlName="email">`  
`      </div>`  
`      <div class="form-group">`  
`        <label for="password">Mot de passe</label>`  
`        <input type="password"`  
`               id="password"`  
`               class="form-control"`  
`               formControlName="password">`  
`      </div>`  
`      <button class="btn btn-primary"`  
`              type="submit"`  
`              [disabled]="signinForm.invalid">Se connecter</button>`  
`    </form>`  
`    <p class="text-danger">{{ errorMessage }}</p>`  
`  </div>`  
`</div>`

## Header
In _src/app/navigation/header/header.component.ts_, add :  
`...`  
`import * as firebase from 'firebase';`  
`import { AuthService } from '../../services/auth/auth.service';`  
`...`  
`export class HeaderComponent implements OnInit {`  
`  isAuth: boolean;`  
`  ...`  
`  constructor(private authService: AuthService) { }`  
`  ngOnInit() {`  
`    firebase.auth().onAuthStateChanged(`  
`      (user) => {`  
`        if(user) {`  
`          this.isAuth = true;`  
`        } else {`  
`          this.isAuth = false;`  
`        }`  
`      }`  
`    );`  
`  }`  
`  onSignOut() {`  
`    this.authService.signOutUser();`  
`  }`  
`  ...`  
`}`  

In _src/app/navigation/header/header.component.html_, add :  
`<mat-toolbar color="primary">`  
`...`  
`  <div fxFlex fxLayout fxLayoutAlign="end" fxHide.xs>`  
`    <ul fxLayout fxLayoutGap="15px" class="navigation-items">`  
`      ...`  
`      <li *ngIf="isAuth">`  
`        <button routerLink="/account" mat-flat-button color="accent">`  
`          <mat-icon>account_circle</mat-icon> Profile`  
`        </button>`  
`        <button (click)="onSignOut()" mat-button>`  
`          <mat-icon>exit_to_app</mat-icon> Sign out`  
`        </button>`  
`      </li>`  
`      <li *ngIf="!isAuth">`  
`        <button routerLink="/signin" mat-button>`  
`          <mat-icon>person</mat-icon> Sign in`  
`        </button>`  
`        <button routerLink="/signup" mat-flat-button color="accent">`  
`          <mat-icon>person_add</mat-icon> Sign up`  
`        </button>`  
`      </li>`  
`    </ul>`  
`  </div>`  
`</mat-toolbar>`

# Authentication Guard
`npm i rxjs`  
`ng g s services/authGuard/authGuard`

In _src/app/services/authGuard/authGuard.service.ts_, add :  
`...`  
`import { CanActivate, Router } from '@angular/router';`  
`import { Observable } from 'rxjs';`  
`import * as firebase from 'firebase';`  
`...`  
`export class AuthGuardService implements CanActivate {`  
`  constructor(private router: Router) { }`  
`  canActivate(): Observable<boolean> | Promise<boolean> | boolean {`  
`    return new Promise(`  
`      (resolve, reject) => {`  
`        firebase.auth().onAuthStateChanged(`  
`          (user) => {`  
`            if(user) {`  
`              resolve(true);`  
`            } else {`  
`              this.router.navigate(['signin']);`  
`              resolve(false);`  
`            }`  
`          }`  
`        );`  
`      }`  
`    );`  
`  }`  
`}`

In _src/app/app-routing.module.ts_, add :  
`...`  
`const routes: Routes = [`  
`  { path: '', component: HomeComponent },`  
`  { path: 'signup', component: SignupComponent },`  
`  { path: 'signin', component: SigninComponent },`  
`  { path: 'article', component: BookListComponent },`  
`  { path: 'article/new', canActivate: [AuthGuardService], component: BookFormComponent },`  
`  { path: 'article/view/:id', canActivate: [AuthGuardService], component: SingleBookComponent },`  
`  { path: 'article/edit/:id', canActivate: [AuthGuardService], component: SingleBookComponent },`  
`  { path: 'article/delete/:id', canActivate: [AuthGuardService], component: SingleBookComponent },`  
`  { path: '**', component: PageNotFoundComponent }`  
`];`  
`...`