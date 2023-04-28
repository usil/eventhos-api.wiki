# Gets The Received Events - Technical

## Data model - b8ab486c3326


![image](https://user-images.githubusercontent.com/66818290/235246034-5ddb7488-fca3-48cc-8854-7d826a8a458e.png)

<!--
@startuml
' hide the spot
hide circle

' avoid problems with angled crows feet
skinparam linetype ortho

entity "received_event" as e01 {
  id: int
  --
  event_id : int
  --
  received_request: mediumtext
  --
  received_at: timestamp
}

entity "contract_exc_detail" as e02 {
  id : int
  --
  contract_id : int
  --
  received_event_id: int
  --
  state: varchar
  --
  attempts: int
  --
  is_aborted: tinyint
}

e01 ||..o{ e02
@enduml
-->


***note: The principal table is received_event***

## Redactors

| redactor     | last updated |
| :----------- | ------------ |
| Diego Ramos | 28 April 2023  |


