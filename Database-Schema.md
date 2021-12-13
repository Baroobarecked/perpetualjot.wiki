# Database

## Tables

### Users
| property | datatype |
| --- | --- |
| id | integer |
| username | string |
| Email | string |
| Password | string |
| createdAt | date | 
| updatedAt | date |

### Notebooks
| property | datatype |
| --- | --- |
| id | integer |
| userId | integer |
| Title | string |
| createdAt | date | 
| updatedAt | date |

### Note
| property | datatype |
| --- | --- |
| id | integer |
| userId | integer |
| notebookId | integer |
| Title | string |
| Content | text | 
| createdAt | date | 
| updatedAt | date |