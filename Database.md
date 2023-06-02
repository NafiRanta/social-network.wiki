Welcome to the Database social-network wiki!

We have the following tables:

**Users**

This table will contain a user's information such as ```UserID```, ```FirstName```, ```LastName```, ```Email```, ```Password``` and other information

**Posts**

This table will contain all information of a post contains ```Image``` type blob, ```Availability``` with 3 types: public/private/custom => When custom then store the excluded friends in the ```ExcludedFriends``` column

**PostLikes**

This table represent likes for a post. One post contains many likes (one-to-many relationship), but one like only aligns with one ```AuthorID``` (one-to-one)

**Messages**

As the name suggests, this table will store messages with properties such as ```Type``` (text, image, video, etc.), ```Content```, and timestamps for message delivery. The message will also have a corresponding ```ChatID``` or ```GroupChatID```

**Chats**

This table basically represents a private chat between two users and can contain multiple messages ```MessageIDs```

**UsersChats**

This table maps users and chats as multiple users can have multiple chats (Many-to-Many relationship)

```In a database, an N:M (many-to-many) relationship refers to a situation where multiple records in one table are associated with multiple records in another table. It means that each record in the first table can be related to multiple records in the second table, and vice versa```

Example: 
| UsersChats | UserID | ChatID |
| --- | ----------- | --- |
| 1 | 1 | 2 |
| 1 | 2 | 2 |
| 1 | 3 | 1 |
| 1 | 1 | 1 |


