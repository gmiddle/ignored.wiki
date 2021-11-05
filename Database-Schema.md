| **users**         | ****         | ****        |
|-------------------|--------------|-------------|
| column name       | data type    | details     |
|-------------------|--------------|-------------|
| id                | int          | primary key |
| email             | string(256)  |             |
| hashedPassword    | string       |             |
| username          | string(30)   |             |
| profilePic        | string       |             |
| createdAt         | timestamp    |             |
| updatedAt         | timestamp    |             |
| serverList        | string       |             |
| privateServerList | string       |             |


| servers           |              |             |
|-------------------|--------------|-------------|
| column name       | data type    | details     |
|-------------------|--------------|-------------|
| id                | int          | primary key |
| name              | string(80)   |             |
| description       | string(750)  |             |
| serverImg         | string       |             |
| serverInviteKey   | string       |             |
| createdAt         | timestamp    |             |
| updatedAt         | timestamp    |             |



| private_servers   |              |             |
|-------------------|--------------|-------------|
| column name       | data type    | details     |
|-------------------|--------------|-------------|
| id                | int          | primary key |
| name              | string(80)   |             |
| description       | string(750)  |             |
| serverImg         | string       |             |
| createdAt         | timestamp    |             |
| updatedAt         | timestamp    |             |
|                   |              |             |


| channels          |              |             |
|-------------------|--------------|-------------|
| column name       | data type    | details     |
|-------------------|--------------|-------------|
| id                | int          | primary key |
| name              | string(80)   |             |
| topic             | string(80)   |             |
| createdAt         | timestamp    |             |
| updatedAt         | timestamp    |             |
| serverId          | int          |             |
|                   |              |             |
|                   |              |             |
| messages          |              |             |
|-------------------|--------------|-------------|
| column name       | data type    | details     |
|-------------------|--------------|-------------|
| id                | int          | primary key |
| content           | string(2000) |             |
| createdAt         | timestamp    |             |
| updatedAt         | timestamp    |             |
| channelId         | int          |             |
| userId            | int          |             |
|                   |              |             |
|                   |              |             |
| friendships       |              |             |
|-------------------|--------------|-------------|
| column name       | data type    | details     |
|-------------------|--------------|-------------|
| id                | int          | primary key |
| inviteId          | string       |             |
| accepted          | boolean      |             |
| createdAt         | timestamp    |             |
| updatedAt         | timestamp    |             |
| userId            | int          |             |
| followerId        | int          |             |
|                   |              |             |
|                   |              |             |
|                   |              |             |
| private_channels  |              |             |
|-------------------|--------------|-------------|
| column name       | data type    | details     |
|-------------------|--------------|-------------|
| id                | int          | primary key |
| name              | string(80)   |             |
| topic             | string(80)   |             |
| createdAt         | timestamp    |             |
| updatedAt         | timestamp    |             |
| serverId          | int          |             |
|                   |              |             |
|                   |              |             |
| private_messages  |              |             |
|-------------------|--------------|-------------|
| column name       | data type    | details     |
|-------------------|--------------|-------------|
| id                | int          | primary key |
| content           | string(2000) |             |
| createdAt         | timestamp    |             |
| updatedAt         | timestamp    |             |
| channelId         | int          |             |
| userId            | int          |             |