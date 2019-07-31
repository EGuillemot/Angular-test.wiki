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