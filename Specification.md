# Specification

`🚚 Delivery Dynamics. Empowering Your Deliveries.`

> Welcome to the heart of our operations where precision meets efficiency. Our Specification page outlines the core mechanics that drive our delivery success.    
> - Innovative Routing: Harnessing advanced algorithms to ensure timely deliveries.    
> - Packaging Perfection: Tailoring solutions for secure and pristine package conditions.    
> - Fleet Features: Showcasing our state-of-the-art vehicles designed for reliability.      
> - Customer Connect: Prioritizing seamless communication for an unparalleled service experience.
       
> _Let’s deliver excellence together._

***

`Project Objects`

> ### User Object

> Variables:
> - **login**, represents user's login;
> - **password**, represents user's password;
> - **status**, represents user's status.

> Functions:
> - **register()** - function for registering user in the system, returns bool-status of success;
> - **authorization()** - function for checking the status of user in the system, returns status.

> Enumeration (Status):
> - **GUEST: 0** - guest of the system, observing rights;
> - **CUSTOMER: 1** - user-customer of the system, observing & shopping rights;
> - **MANUFACTURER: 2** - user-manufacturer of the system, observing & offering rights.

> ### Class diagram

```mermaid

---
title: Object diagram
---

classDiagram

class Status {
    <<enumeration>>
    GUEST
    CUSTOMER
    MANUFACTURER
}

class User {
    -login : string
    -password : string
    -status: Status
    +register() bool
    +authorization() Status
}

User <-- "1" Status

```

***

`Project Components`

> ### Component diagram

```mermaid

classDiagram

    namespace Application {

        class System {
            <<component>>
        }

    }

```

> ### File diagram

```mermaid

flowchart TD

```

***

`Project Database`

> ### Database diagram

```mermaid

classDiagram

       class CUSTOMER {
           + id : PRIMARY INTEGER
           + login : TEXT
           + password : TEXT
           + address : TEXT
       }
       
       class MANUFACTURER {
           + id : PRIMARY INTEGER
           + login : TEXT
           + password : TEXT
           + name : TEXT
           + description : TEXT
           + address : TEXT
       }

       class PRODUCT {
           + id : PRIMARY INTEGER
           + name : TEXT
           + description : TEXT
           + price : REAL
           + manufacturer: INTEGER
       }

       class RELATIONS {
           + id : PRIMARY INTEGER
           + code : TEXT
           + customer : INTEGER
       }

       class RECEIPT {
           + id : PRIMARY INTEGER
           + code: TEXT
           + product: TEXT
           + quantity: INTEGER
       }
       
       class CONFIG {
           + id : PRIMARY INTEGER
           + type : TEXT
           + description : TEXT
       }

   MANUFACTURER <|-- PRODUCT
   PRODUCT <|-- RECEIPT
   CUSTOMER --|> RELATIONS
   RECEIPT <|-- RELATIONS
   CUSTOMER --|> PRODUCT

```