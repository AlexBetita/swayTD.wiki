![image](https://user-images.githubusercontent.com/77173456/123768625-58f69a00-d87d-11eb-8869-e88a02b76c0a.png)

### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| username     | varchar(20)    |   not null |
| hashedPassword | varbinary   |    not null |
| currency | bigint    | default 0 |
|email | varchar(320) | not null, unique|
|profileImage| varchar(256)| |
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### scores
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|score| bigint| not null|
|user_id| int | not null, FK(references: > users.id)|
|map_id| int| not null, FK(references: > maps.id)|
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### maps
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|name| varchar| not null|
|paths| bigint| not null|
|map_size| varchar| not null|
|user_id| int | not null, FK(references: > users.id)|
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### towers
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|name| varchar| not null|
|cost| float| not null|
|damage| float| not null|
|range| float| not null|
|attack_speed| float| not null|
|mods| textarea||
|user_id| int | not null, FK(references: > users.id)|
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|


