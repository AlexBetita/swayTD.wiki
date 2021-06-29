![image](https://user-images.githubusercontent.com/77173456/123756497-d61c1200-d871-11eb-861c-49c1d29fe640.png)

### users
|column name    | data type          | constraints  |
| ------------- |:-------------:| -----:|
| id    | int | primary key, auto increment|
| username     | varchar(20)    |   not null |
| hashedPassword | varbinary   |    not null |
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
|paths| bigint| not null|
|user_id| int | not null, FK(references: > users.id)|
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|

### towers
|column name| data type| constraints|
|-------|-------|------|
| id    | int | primary key, auto increment|
|cost| float| not null|
|damage| float| not null|
|range| float| not null|
|attack_speed| float| not null|
|mods| textarea||
|user_id| int | not null, FK(references: > users.id)|
|createdAt| datetime| now(), not null|
|updatedAt| datetime| now(), not null|


