#### Database Table:
Table Name: PascalCase (Singular)  
Column Name: camelCase  
(Note: All columns are non-nullable except timestamps)
 * id: int
 * status: string
 * createdAt: timestamp
 * updatedAt: timestamp
 * deletedAt: timestamp

#### Process:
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
