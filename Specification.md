# Specification

## Project Components

```mermaid

---
title: Component diagram
---


classDiagram

    namespace Application {

        class System {
            <<component>>
        }

    }

```

```mermaid

---
title: File diagram
---

flowchart TD



```



## Project Database

### Database diagram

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