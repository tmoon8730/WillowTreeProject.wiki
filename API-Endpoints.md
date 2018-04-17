There are several RESTful API endpoints exposed in the project. They are primarily the basic CRUD operations on both the assets and the annotations (also referred to as notes). 

Here are a list of the endpoints available and which REST operation they use.

| Endpoint             | REST Operation | Purpose                                    |
|----------------------|----------------|--------------------------------------------|
| /                    | GET            | Return all assets                          |
| /                    | POST           | Create a new asset based off the JSON body |
| /`<asset name>`        | DELETE         | Remove an asset with name `<asset name>`     |
| /`<asset name>`/notes  | GET            | Return all notes for one asset             |
| /`<asset name>`/notes/ | POST           | Create a new asset based off the JSON body |