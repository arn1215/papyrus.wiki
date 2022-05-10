![image](https://user-images.githubusercontent.com/55769045/167667863-84aea76f-6b0c-49bc-a423-734b25568e65.png)
# users
|      users     |                    |
|:--------------:|--------------------|
|       id       | int, pk, not null  |
|    userName    | varchar, not null  | 
|      email     | varchar, unique, not null|
| hashedPassword | varchar, not null   |
|    createdAt   | timestamp |
|    updatedAt   | timestamp |

# notes
|   Notes   |                               |
|:---------:|-------------------------------|
| id        | int, pk, not null             |
| userId    | int, fk, not null (ref:users) |
| title     | varchar, not null             |
| content   | text, not null                |
| notebookId| int, not null (ref:notebooks  |
| createdAt | timestamp                     |
| updatedAt | timestamp                     |

# notebooks
| Notebooks |                               |
|:---------:|-------------------------------|
| id        | int, pk, not null             |
| userId    | int, fk, not null (ref:users) |
| title     | varchar, not null             |
| createdAt | timestamp                     |
| updatedAt | timestamp                     |

# tags
|    Tags   |                               |
|:---------:|-------------------------------|
| id        | int, pk, not null             |
| noteId    | int, fk, not null (ref:notes) |
| name      | varchar, not null             |
| createdAt | timestamp                     |
| updatedAt | timestamp                     |