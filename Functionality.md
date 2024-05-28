# Functionality

## `🐝 Welcome to Bumblebee Delivery Solutions`

> Effortless Shipping, Reliable Service.         
At Bumblebee Delivery Solutions, we’re committed to providing you with fast, efficient, and dependable delivery services. Our cutting-edge technology ensures your packages are delivered on time, every time.

> Our Promise:
> - **Speed**: Lightning-fast deliveries that keep pace with your demands.
> - **Precision**: Accurate tracking to ensure your packages are always in sight.
> - **Trust**: A dedicated team that guarantees your deliveries are handled with care.

***

## `Use-case`

```mermaid

---
title: Case diagram
---

flowchart TD;

   User((User))-->Action_1[Register]-->Action_2[Authorization]-->Application((Application))-->Action_3[Validate]-->Database[(Database)]

   User((User))---Manufacturer((Manufacturer))-->Action_4[View application]  
   Action_9[View gallery]-->Action_16[Add product]-->Application((Application))
   Manufacturer((Manufacturer))-->Action_8[View profile]
   Manufacturer((Manufacturer))-->Action_9[View gallery]
   

   User((User))---Customer((Customer))-->Action_4[View application]-->Application((Application))-->Action_5[Upload]-->Database[(Database)]-. Update view .->User((User))   
   Action_6[View map]---GeoAPI((GeoAPI))-->Action_10[Tag delivery]-->Application((Application))
   Action_9[View gallery]-->Action_14[View product]-->Application((Application))
   Action_9[View gallery]-->Action_15[Order product]-->Application((Application))
   Action_8[View profile]-->Action_13[Update profile]-->Application((Application))
   Action_7[View cart]-->Action_11[Update cart]-->Application((Application))
   Action_7[View cart]-->Action_12[Make order]-->Application((Application))
   Customer((Customer))-->Action_6[View map]-->Action_4[View application]
   Customer((Customer))-->Action_7[View cart]-->Action_4[View application]
   Customer((Customer))-->Action_8[View profile]-->Action_4[View application]
   Customer((Customer))-->Action_9[View gallery]-->Action_4[View application]
   



   Manufacturer((Manufacturer))-.->Customer((Customer))
   Customer((Customer))-.->Manufacturer((Manufacturer))

```


***

## `Sequences of Use`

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

***

## `🚀 Get Started`

> Join the Bumblebee hive and experience the pinnacle of delivery services. Sign up today and let us take the weight off your shoulders!