# Functionality

## Use-case

```mermaid

---
title: Case diagram
---

flowchart TD;

   User((User))-->Action_1[Register]-->Action_2[Authorisation]-->Application((Application))-->Action_3[Validate]-->Database[(Database)]
   User((User))-. Customer .->Action_4[View]-->Application((Application))-->Action_5[Upload]-->Database[(Database)]   

```

## User Sequences

```mermaid

---
title: Sequence diagram
---

sequenceDiagram

Customer->>Application: login
    par Verification
        loop hourly
            Application->>+Customer: check login
            Customer-->>-Application: login
            alt success
                Application-->>Customer: continue session
            else fail
                Application-->>Customer: finish session
            end
        end
    and Session
        Customer-->>+Application: session
        par interact shopping
            Customer-->>Application: add a product
            alt success
                Application-->>Database: update info
            else fail
                Application-->>Customer: error message
            end
        and interact map
            Customer-->>Application: show shop-mapping
            Application-->>Customer: shop-mapping view
        and interact profile
            Customer-->>Application: edit a profile
            alt success
                Application-->>Database: update info
            else fail
                Application-->>Customer: error message
            end
        and interact cart
            Customer-->>Application: show cart
            Application-->>Customer: cart view
            par interact order
                Customer-->>Application: verify order
                alt success
                    Application-->>Database: update info
                    Application-->>+Network: ship order
                    Network-->>-Customer: receive order
                else fail
                    Application-->>Customer: error message
                end
            and interact products
                Customer-->>Application: change cart
                alt success
                    Application-->>Database: update info
                else fail
                    Application-->>Customer: error message
                end
            end
        end
    end

```