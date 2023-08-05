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

# Common Library

The common library will be hosted in a separate git repo.

The sharing mechanism will be done via NPM, therefore, all shared functions will be TypeScript.

Shared elements include:

- Errors - so the services are consistent in their errors.
- Events - so the services are consistent in their events publishing and listening.
- Middleware - for request validation, error handling and user authorisation.

Below is a non-exhaustive list of the components included within the common module. The purpose for documenting these elements is to illustrate some of the available functionality as well as the type of components that are consider "common".

## Errors
- A base class for `CustomError` that all other error classes are built on. Requires a `statusCode` and error message.
- `BadRequestError` statusCode: 400.
- `DatabaseConnectionError` statusCode: 500.
- `NotAuthorisedError` statusCode: 401.
- `NotFoundError` statusCode: 404.
- `RequestValidationError` as a catch all. StatusCode: 400.

## Events
- `Subjects` a restricted list of event subjects. E.g. `ticket:created`, `ticket:updated`, etc
- `Publisher` a base publisher that all publishers extend from. Handles the publishing to the event bus.
- `Listener` a base listener that all listeners extend from. Handles subscription options configuration and listening.
- Other events related to the services are put here so services have a source of truth for events. This makes it much safer for services to communicate to one another. E.g. `TicketUpdatedEvent`.

## Middlewares
- `currentUser` attaches the information about the signed in user to `req.session` from the JSON web token, making it much easier to check things such as authorisation.
- `errorHandler` handles all custom errors and ensures a catch all error is returned if the error instance is not `CustomError`.
- `requireAuth` throws an error if the user is not authorised to perform an action.
- `validateRequest` throws a `RequestValidationError` if the request has invalid parameters.

## Publishing the module

The module will be made available via [npm](https://www.npmjs.com/).

`npm run pub` to stage and commit changes, then build and publish the package to npm. While this is not ideal from a git perspective (since it doesn't provide useful commit messages), it is convenient in an efficiency sense. If the project was to increase in size or gain users, then this publication method should be replaced by one that better documents the changes via git.