_TODO - high level view of components with draw.io_

_TODO - add key design decisions_

# Resources
## User
| Name     | Type   |
| -------- | ------ |
| email    | string |
| password | string |

## Ticket
| Name    | Type         |
| --------| ------------ |
| title   | string       |
| price   | number       |
| userId  | ref to user  |
| orderId | ref to order |

## Order
| Name      | Type            |
| --------- | --------------- |
| userId    | ref to user     |
| status    | _order status*_ |
| ticketId  | ref to ticket   |
| expiresAt | Date            |

> order status: Created, Cancelled, AwaitingPayment, Completed

## Charge
| Name           | Type             |
| -------------- | ---------------- |
| orderId        | ref to order     |
| status         | _charge status*_ |
| amount         | number           |
| stripeId       | string           |
| stripeRefundId | string           |

> charge status: Created, Failed, Completed

# Services
| Name           | Responsibilities                                                                            |
| -------------- | ------------------------------------------------------------------------------------------- |
| **auth**       | Sign up, sign in and sign out.                                                              |
| **ticket**     | Ticket creation and editing. Knowing if a ticket can be updated.                            |
| **order**      | Order creation and editing.                                                                 |
| **expiration** | Watches order creation and expires them after a certain time (15 mins).                     |
| **payments**   | Handles card payments, cancels order if payment fails, completes order if payment succeeds. |

# Events
| Name           | Type | Description |
| -------------- | --- | ---|
| UserCreated    | User | |
| UserUpdated    | User | |
| OrderCreated   | Order | |
| OrderCancelled | Order | |
| OrderExpired   | Order | |
| TicketCreated  | Ticket| |
| TicketUpdated  | Ticket | |
| ChargeCreated  | Charge | |
