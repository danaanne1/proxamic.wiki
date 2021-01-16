### Get rid of your mapping and serialization code NOW
It is estimated that as much as 80% of the code written in data driven subsystems revolves around serialization, translation, synchronization, and data movement between subsystems. Proxamic eliminates all of that. 

What could be accomplished with 80% more time to focus on relevant feature development?

# Proxamic
**Proxamic** is a java library that aims to eliminate writing code to bridge between data and storage.

With **Proxamic**, write classes to define your data and then you use them. The rest is automatic.

## Design goals ie how **Proxamic** Works

From the programs perspective
1. Define an interface for your data. Annotate as required.
2. Create a data document
3. **Proxamic** dyamically implements your interface class as a view _over_ your document.

From the architects perspective
* _Proxamic_ documents can be created in any number of subsystems: memory, files, memory mapped io, cloud, database, etc  
* Documents generally remain connected to their subsystems, and support indirect referencing. So once a document is obtained... an easily encapsulated transaction or traversal are generally all that is required to modify an entire subset of data.
* Documents support multiple views, making it easy to hide meta and out of band data without complicating data classes.
* Proxamic supports rollback capable transactions across multiple documents.
* Proxamic is highly performant, and designed from the start for massive scale in the cloud.

From the business perspective
* Cloud implementations of Proxamic are a highly efficient and the most COST EFFECTIVE way to store and interact data
* Proxamic implementations are easily wrapped in test harnesses, allowing for easy hardening
* Proxamic documents can be encrypted transparently at multiple levels, and are suitable for hardened cases. 
* Development patterns using proxamic are significantly smaller than traditional methods, easier to read, and easy to build on.



  

