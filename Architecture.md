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