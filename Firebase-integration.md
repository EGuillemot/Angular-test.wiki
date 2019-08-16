# In Firebase
Create a project in Firebase and click on '_**Add an application**_' and '_**Web**_'

# In the application
`npm install firebase`

In _src/app/**app.component.ts**_, add :
```typescript
import * as firebase from 'firebase';
...
export class AppComponent {
  ...
  constructor() {
    const config = {
      <!-- Copy/Paste the given resources : -->
      apiKey: ...
      ...
      appId: ...
    };
    firebase.initializeApp(config);
  }
}
```

***

# DID RUN `npm audit` and `npm audit fix`
***
