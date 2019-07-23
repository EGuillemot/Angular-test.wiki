# Integrate Firebase to the application
`npm install firebase`

Create a project in Firebase and click on '_Add an application_' and '_Web_'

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

# Activate authentification
## In Firebase
Activate authentification on Firebase and choose mail/password connexion mode

## Create methods
Then run `ng g c services/auth`  
In _src/app/services/auth/auth.component.ts_, add :  
`...`  
`import * as firebase from 'firebase';`  
`...`  
`export class AuthComponent implements OnInit {`  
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

## Add templates