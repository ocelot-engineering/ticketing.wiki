# High Level Design
<img width="703" alt="image" src="https://github.com/ocelot-engineering/ticketing/assets/19709369/61bece71-7185-4939-ae55-78ab80510e2b">

***
- All services will be built with TypeScript and node.
- All services will use mongo DB expect for the expiration service (which will use Redis)
- Event bus will be NATS streaming server.
- Client service will be a React application built with Next.js.
- A common utilities library will be used to share common functionality and definitions between services. This will be a separate git repo.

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
| Name           | Type   |
| -------------- | ------ |
| UserCreated    | User   |
| UserUpdated    | User   |
| OrderCreated   | Order  |
| OrderCancelled | Order  |
| OrderExpired   | Order  |
| TicketCreated  | Ticket |
| TicketUpdated  | Ticket |
| ChargeCreated  | Charge |

# Event Flow

| Event             | Publisher | Listener   | Reasons                                                     |
| ----------------- | --------- | ---------- | ----------------------------------------------------------- |
| `ticket:created`  | Tickets   | Orders     | Listener to know valid tickets and price.                   |
| `ticket:updated`  | Tickets   | Orders     | Listener to know price change and if a ticket is reserved.  |
| `order:created`   | Orders    | Tickets    | Listener to know when a ticket has been reserved.           |
| `order:created`   | Orders    | Payments   | Listener to know that an order may be about to be paid for. |
| `order:created`   | Orders    | Expiration | Listener to start a timer until order expires.              |
| `order:cancelled` | Orders    | Tickets    | Listener to unreserve a ticket if the order is cancelled.   |
| `order:cancelled` | Orders    | Payments   | Listener to reject payments if the order is cancelled.      |


# Client

The client will be a basic [Next.js](https://nextjs.org/) application. Because this project is focused on the backend, the client will be the bare bones of a user interface.

## Pages
- auth
  - sign in
  - sign out
  - sign up
- tickets
  - __TODO__
- orders
  - __TODO__

# Infrastructure

- Services will be managed via Kubernetes.
- There will usually be a deployment for each service and it's associated database.
- Other deployments include one for the NATS streaming server (event bus) and the Ingress controller.

## Ingress controller

The ingress controller sends traffic to the appropriate pod.

- The **client** sends requests to the **load balancer**.
- The **load balancer** allows traffic to enter the Kubernetes cluster and passes it onto the **ingress controller** pod.
- The **ingress controller** directs the traffic to the appropriate **cluster ip** which then gets send to the appropriate **service** pod.
- The advantage of this, is that the client doesn't have to worry about which service to send traffic to. It is only concerned about the route. Therefore if the backend changes (such as splitting a service into two services), the client doesn't have to change to handle the new backend, only the Ingress controller pod does.

