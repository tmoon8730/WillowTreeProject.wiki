## Database Suggestion - MySQL

### MySQL

In continuing this RESTful API project the standard database would be a [MySQL](https://www.mysql.com/) relational database. With something of the scale and use that this system entails it would be beneficial to use a set schema with the relational database rather than the flexible schema of a non-relational database such as [MongoDB](https://www.mongodb.com/).  

### Database Schema

For a proper schema this project could be implemented with two tables; one for the assets, and another for the annotation notes. Below are some tables describing the needed columns of these tables.

#### Asset Table
| Column Name | Type         | Key     |
|-------------|--------------|---------|
| id          | int          | primary |
| name        | varchar(50)  |         |
| uri         | varchar(255) |         |
| note_id     | int          | foreign |


#### Annotation Table

| Column Name | Type         | Key     |
|-------------|--------------|---------|
| id          | int          | primary |
| noteText    | varchar(255) |         |
| asset_id    | int          | foreign |

## Replication Strategy - Semi-Synchronous Replication
In order to have the same asset data available from multiple server locations a database replication strategy would need to be employed. There are several different strategies commonly employed (such as group replication or standard asynchronous replication) but for this project a Semi-Synchronous Replication strategy would work the best. The semi-synchronous strategy guarantees that a transaction is correctly copied by having the master MySQL server wait until at least one of the worker servers has ACKed the reception of the transaction. While this strategy has a slight performance impact over the async methods it allows for additional data integrity which is important on a large system. 