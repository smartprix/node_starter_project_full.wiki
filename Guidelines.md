#### Javascript Clean Coding
* https://github.com/ryanmcdermott/clean-code-javascript
* https://github.com/i0natan/nodebestpractices

#### Database Table:
Table Name: PascalCase (Singular)  
Column Name: camelCase  
(Note: All columns are non-nullable except timestamps)
* id: int
* status: string
* createdAt: timestamp
* updatedAt: timestamp
* deletedAt: timestamp

#### GraphQL:
* Always try to use inbuilt resolvers in `xorm` because they contain some important optimizations (batching & caching)
* There are four resolvers (you can see the documentation at [XORM](https://github.com/smartprix/xorm))
  ```
  getFindOneResolver() => resolver for a query that returns a single item
  getRelationResolver(relationName) => resolver for a relation
  getDeleteByIdResolver() => resolver for delete item mutation
  getFindByIdSubResolver() => this should generally not be needed. use relation resolver instead.
  ```
  * To get an item by its id, use `findById` instead of `where`
  * Similarly for deleting by id, use `deleteById`
* Don't make your resolvers big, don't write too much logic in them. Make a function in your model and call that from the resolver.

### Frontend:
* Forms 
  * do not mark all fields required
  * labels should be well formatted
    * eg. timeLimit => Time Limit (Minutes)
  * keep values in human readable format
    * eg. timeLimit seconds => minutes
  * give dropdown or checkbox (to select fields) from defined choices
  * use suggest component
  * show fields in correct order and group relevant fields together
  * gutter should not be more than 12 between columns
  * utilize all 24 columns (don't leave empty columns on right side)
  * do not show id, where you can show name
    * eg. user -> userId(12) [WRONG], instead use, User Name(Aarush) [Correct]

### Process:
1. create table in migration.
2. make model & define required fields (JSON schema)
3. define relationships in model
4. make schema
5. make resolvers
6. add to lib/index & graphql.js
7. testing
8. make API functions in frontend (api folders)
9. make list component
10. make single item & form component
11. add to right modal
12. add to sidebar & routes