# Gets The Received Events - Technial

## Data model


```
@startuml
' hide the spot
hide circle

' avoid problems with angled crows feet
skinparam linetype ortho

entity "Complex Table" as e01 {
  e1_id : number
  --
  name : text , lorepsum ipsom
}

entity "Entity02" as e02 {
  e2_id : number
  --
  e1_id : number , lorepsum ipsom
}

entity "Entity03" as e03 {
  e3_id : number
  --
  e1_id : number, lorepsum ipsom
}

class "Simple Table" {
  c1 : number, lorepsum ipsom
  --
  c2 : date, lorepsum ipsom
}

e01 ||..o{ e02
e01 |o..o{ e03

@enduml
```



## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Diego Ramos | 27 April 2023  |


