# Eventhos 0.0.1

Eventhos api, which endpoints will be consumed by the eventhos UI. You can check them in the endpoints section.

## What is eventhos?

Eventhos is an open source system/platform that applies event based architecture principles to let an average user choreography the diverse systems, SaaS or microservice that an enterprise uses, interconnecting them.

To take a deep look into how eventhos works check the [documentation](https://github.com/usil/eventhos-docs).

## Requirements

- nodejs >= 14

## Cluster Mode

Modify the CPU_COUNT environment variables with the number of CPUs that you want to use.

## Data base

For the moment eventhos works with a mysql database using knex, you should pass your database information in the environment variables.

## Security

To secure endpoints and generate users, clients and their respective credentials we use the [oauth2-starter library](https://github.com/usil/nodeboot-oauth2-starter/wiki). This library will create a `credentials.txt` file with the admin credentials.

Eventhos will create the authentication database in the same database that you passed for eventhos. In the environment variables you will also need to pass a jwt secret and a crypto secret.

Use the client id, secret and access token to manage the access of a system to certain events.

## Docker

Just run `docker-compose up -d`

## Environment

You should create an .env file with the following:

```text
DATA_BASE_NAME = eventhos
DATA_BASE_HOST = <your-ip>
DATA_BASE_PORT = 3306
DATA_BASE_USER = root
DATA_BASE_PASSWORD = abcdefg
PORT = 1000
CPU_COUNT = <number of CPUs to use>
JWT_SECRET = supersecret
CRYPTO_KEY = supersecret
```

## License

[MIT](./LICENSE)

## Contributors

<table>
  <tbody>
    <td>
      <img src="https://i.ibb.co/88Tp6n5/Recurso-7.png" width="100px;"/>
      <br />
      <label><a href="https://github.com/TacEtarip">Luis Huertas</a></label>
      <br />
    </td>
    <td>
      <img src="https://avatars0.githubusercontent.com/u/3322836?s=460&v=4" width="100px;"/>
      <br />
      <label><a href="http://jrichardsz.github.io/">JRichardsz</a></label>
      <br />
    </td>
  </tbody>
</table>
