Trade-offs
Realtime Database
Firestore
How to example

**Data model**

Both Realtime Database and Cloud Firestore are NoSQL Databases.

**Realtime Database**	
* Stores data as one large JSON tree.
* Simple data is very easy to store.
* Complex, hierarchical data is harder to organize at scale.

**Cloud Firestore**
* Stores data in documents organized in collections.
* Simple data is easy to store in documents, which are very similar to JSON.
* Complex, hierarchical data is easier to organize at scale, using subcollections within documents.
* Requires less denormalization and data flattening.
***
**Authentication**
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

