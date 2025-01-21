### Setting up Docker Compose

This project is deployed using Docker Compose.

The `compose.yml` and `compose.override.yml` files are used to deploy the app.
Both files are able to deploy the app as is, but it is recommended to at least update the database password.

Here are some of the configuration options for the different containers:

#### budget-board-server

This container runs the back-end API of the app.

| Option                | Details                                                                                                                                                                                    |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| POSTGRES_HOST         | The host for the PostgreSQL database. You shouldn't need to edit this unless you are hosting your own PostgreSQL database.                                                                 |
| POSTGRES_DATABASE     | The PostgreSQL database name. This should match the variable `POSTGRES_DB` under the budget-board-db container.                                                                            |
| POSTGRES_USER         | The PostgreSQL database user that budget board will use to connect to and interact with the database. This should match the variable of the same name under the budget-board-db container. |
| POSTGRES_PASSWORD     | The user password. This should match the variable of the same name under the budget-board-db container.                                                                                    |
| AUTO_UPDATE_DB        | Setting this to true will automatically update the database when the schema changes. Otherwise, you will need to update it manually.                                                       |
| EMAIL_SENDER          | The email address that will send emails for verification, password resets, etc. See Additional Details for more information about setting this up.                                         |
| EMAIL_SENDER_PASSWORD | The password of the email that will send emails for verification, password resets, etc.                                                                                                    |
| EMAIL_SMTP_HOST       | The host server that will send the email.                                                                                                                                                  |
| DISABLE_AUTO_SYNC     | Set true if you would like to disable the SimpleFIN auto-sync feature.                                                                                                                     |

#### budget-board-db

This container hosts a PostgreSQL database used for storing app data. If you have an existing database or wish to use a cloud-based service, you can omit this container from the overrides file.

| Option            | Details                                                                                                                                                                               |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| POSTGRES_USER     | The PostgreSQL database user that will be used to connect to and interact with the database. This should match the variable of the same name under the budget-board-server container. |
| POSTGRES_PASSWORD | The user password. This should match the variable of the same name under the budget-board-server container.                                                                           |
| POSTGRES_DATABASE | The PostgreSQL database name. This should match `POSTGRES_DB` in the budget-board-server container.                                                                                   |

### Docker Tags

<table>
  <thead>
    <tr>
      <td>Tag(s)</td>
      <td>Description </td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>release</td>
      <td>Latest released build.</td>
    </tr>
    <tr>
      <td>latest</td>
      <td>Latest CI build. Unstable.</td>
    </tr>
    <tr>
      <td>vX</td>
      <td>Latest release of major version X</td>
    </tr>
    <tr>
      <td>vX.Y</td>
      <td>Latest release of major version X and minor version Y</td>
    </tr>
    <tr>
      <td>vX.Y.Z</td>
      <td>Latest release of major version X, minor version Y, and patch version Z</td>
    </tr>
  </tbody>
</table>

### Deploy

Deploy the app by running the following command:

```
docker compose up -d
```

You can now access the app at `localhost:6253`.
