Trade-offs
Realtime Database
Firestore
How to example

Which database is right for your project?
If you're comfortable with a product in beta, use Cloud Firestore for your new projects. Cloud Firestore offers additional functionality, performance, and scalability on an infrastructure designed to support more powerful features in future releases. Expect to see new query types, more robust security rules, and improvements to performance among the advanced features planned for Cloud Firestore.

As you're choosing between database solutions, consider the following differences between Cloud Firestore and the Realtime Database.

Data model
Both Realtime Database and Cloud Firestore are NoSQL Databases.

Realtime Database	
Stores data as one large JSON tree.
Simple data is very easy to store.
Complex, hierarchical data is harder to organize at scale.
Learn more about the Realtime Database data model.

Cloud Firestore
Stores data in documents organized in collections.
Simple data is easy to store in documents, which are very similar to JSON.
Complex, hierarchical data is easier to organize at scale, using subcollections within documents.
Requires less denormalization and data flattening.
Learn more about the Cloud Firestore data model.
