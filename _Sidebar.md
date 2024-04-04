# Eventhos

- [[Home]]

## Configurations

- [[Developer Config|for-developers]]
- [[Queue Config|queue-usage]]

## Deployment

- [[Docker|deployment_docker]]

## Usage

- [[Usage]]

## Endpoints

### Send event

- [[Send Event|Send-Event]]

### Oauth2

- [Get token with client credential grant](https://github.com/usil/nodeboot-oauth2-starter/wiki/generateToken_client_credential)
- More oauth2 enpoints [here](https://github.com/usil/nodeboot-oauth2-starter/wiki)

### For UI 

- get all events
  - GET /event
- create events
  - POST /event
- update events
  - PUT /event
- delete event
  - DELETE /event
- get all received events
  - [[Rest API |GetReceivedEvents]]
  - [[Technical |GetReceivedEventsTechnical]]
- get details of received event 
  - GET /event/received/:id
- get details of executed contracts
  - GET /received/execution-detail/:id
- create system
  - [[Rest API |CreateSystem]]
  - [[Technical |CreateSystemTechnical]]


## Queue Manager

- [[ActiveMQ]]

## Mail notifications

- [[smtp-config]]

## Ports

- [[Ports]]

## Contributions

- [[Contributions]]

## CDN

- [[CDN]]
