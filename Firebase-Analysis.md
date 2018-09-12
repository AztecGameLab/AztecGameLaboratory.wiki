Comparison
---
**Data model**

Both Realtime Database and Cloud Firestore are NoSQL Databases.

**Realtime Database**	
* Stores data as one large JSON tree.
* Simple data is very easy to store.
* Cheaper for apps that make lots of frequent updates
* Complex, hierarchical data is harder to organize at scale.

**Cloud Firestore**
* Stores data in documents (key-value stores) which are grouped and organized in collections (containing more docs).
* _Shallow queries_: can request docs without also retrieving all data underneath.
* Querying scales to size of result set, not data set; queries are fast no matter how large data gets.
* Complex, hierarchical data is easier to organize at scale, using subcollections within documents.
* Requires less denormalization and data flattening.
***
**Authentication**
---
* Either use FirebaseUI or Firebase SDK to authenticate users. FirebaseUI is built on top of Firebase SDK.

**FirebaseUI**
* JS library to streamline user auth with email/password sign-in as well as support for 
providers such as Google/Twitter/Facebook
* Contains React wrapper for easy integration
* Handles cases such as account recovery and account linking
* Mobile-friendly implementation

**Firebase SDK**
* More customizable but requires significantly more configuration
* Supports email, provider, and phone number based sign-in options
---

```
It looks like you're using the development build of the Firebase JS SDK.
When deploying Firebase apps to production, it is advisable to only import
the individual SDK components you intend to use.

For the module builds, these are available in the following manner
(replace <PACKAGE> with the name of a component - i.e. auth, database, etc):

CommonJS Modules:
const firebase = require('firebase/app');
require('firebase/<PACKAGE>');

ES Modules:
import firebase from 'firebase/app';
import 'firebase/<PACKAGE>';
```

Links
---
* Comparisons:
    * https://stackoverflow.com/questions/46549766/whats-the-difference-between-cloud-firestore-and-the-firebase-realtime-database
* [React Wrapper for FirebaseUI](https://github.com/firebase/firebaseui-web-react)
* Web integration: 
    * https://firebase.google.com/docs/auth/web/firebaseui
    * https://github.com/firebase/firebaseui-web
