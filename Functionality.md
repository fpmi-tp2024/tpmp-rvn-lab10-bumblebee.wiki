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

```