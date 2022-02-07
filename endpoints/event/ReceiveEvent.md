# Receive Event

Receive and validates an event executing a contract.

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/event`

**Method** : `POST`

**Auth required** : No

**Permissions required** : none

## Request

**type: query**

```json
{
  "access-key": "token",
  "event-identifier": "some_event"
}
```

**type: body**

```json
{
  "anyJsonKey": "someValue"
}
```

**Request Fields Description**

| key              | value      | description                                               |
| ---------------- | ---------- | --------------------------------------------------------- |
| access-key       | token      | Send client_credentials for a client password for an user |
| event-identifier | some_event | The client id                                             |
| anyJsonKey       | secret     | You can send any body that you want                       |

## Response

```json
{
  "code": 200000,
  "message": "success"
}
```

**Response Fields Description**

| key     | value                        | description    |
| ------- | ---------------------------- | -------------- |
| code    | 200001                       | result code    |
| message | Token generated for client 1 | result message |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description                                                |
| ------ | ---------------------------------------------------------- |
| 500000 | Not categorized error                                      |
| 400020 | Event Id is not a number or event Contract is not an array |
| 400011 | Client can not generate short live token                   |
| 400011 | Client can not generate short live token                   |
| 400024 | The event does not exist.                                  |
| 400004 | Client or user not found                                   |
| 400001 | Incorrect token                                            |
| 200310 | success, but no contracts exists for this event            |
| 200001 | option was created                                         |
