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

## Tickets
Responsibility: Creating and updating tickets.

Route: `/api/tickets/`

| Route            | Method | Body                             | Description |
| -----------------| ------ | -------------------------------- | ----------------------------- |
| /api/tickets     | GET    | -                                | Retrieve all existing tickets |
| /api/tickets/:id | GET    | -                                | Retrieve a single ticket |
| /api/tickets     | POST   | `{title: string, price: number}` | Create a new ticket |
| /api/tickets     | PUT    | `{title: string, price: number}` | Update an existing ticket |

- `price` is assumed to be $USD.

***

## Orders
Responsibility: Creating, updating and paying for orders.

Route: `/api/orders/`

| Route           | Method | Body                 | Description                                    |
| ----------------| ------ | -------------------- | ---------------------------------------------- |
| /api/orders     | GET    | -                    | Retrieve all active orders for the active user |
| /api/orders/:id | GET    | -                    | Get details about a specific order             |
| /api/orders     | POST   | `{ticketId: string}` | Create an order to purchase a specific ticket  |
| /api/orders/:id | DELETE | -                    | Cancel an order                                |

## Expiration
_TODO_

## Payments
_TODO_