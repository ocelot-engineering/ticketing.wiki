# Services
## Auth
Responsibility: Authorization of users.
Route: `/api/users/`

| Route                  | Method | Body                                | Description |
| ---------------------- | ------ | ----------------------------------- | ----------- |
| /api/users/signup      | POST   | `{email: string, password: string}` | Sign up for account |
| /api/users/signin      | POST   | `{email: string, password: string}` | Sign in to existing account |
| /api/users/signout     | POST   | `{}`                                | Sign out of account |
| /api/users/currentuser | GET    | -                                   | Return information about signed in user |

***

## Ticket
Responsibility: Creating and updating tickets.
Route: `/api/ticket/`

| Route                  | Method | Body                                | Description |
| ---------------------- | ------ | ----------------------------------- | ----------- |
| /api/users/signup      | POST   | `{email: string, password: string}` | Sign up for account |
| /api/users/signin      | POST   | `{email: string, password: string}` | Sign in to existing account |
| /api/users/signout     | POST   | `{}`                                | Sign out of account |
| /api/users/currentuser | GET    | -                                   | Return information about signed in user |