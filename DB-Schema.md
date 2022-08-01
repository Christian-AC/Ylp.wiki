
![Untitled (2)](https://user-images.githubusercontent.com/92351444/182240724-96a17ef8-5d6b-4ac5-a45e-753c1dde8fbd.png)



## Users
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| username       | varchar   | not null, unique      | 
| email          | varchar   | not null, unique      |  
| bio            | varchar   | not null              | 
| hashedPassword | varchar   | not null              | 
| createdAt      | timestamp | not null              | 
| updatedAt      | timestamp | not null              | 


## Business
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| name           | varchar   | not null              | 
| userid         | integer   | not null, foreign key |
| address        | varchar   | not null              | 
| city           | varchar   | not null              | 
| state          | varchar   | not null              | 
| phone_number   | varchar   | not null              | 
| website        | varchar   | not null              | 


## Reviews
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| userId         | integer   | not null, foreign key | 
| businessId     | integer   | not null, foreign key | 
| content        | varchar   | not null              |
| rating         | integer   | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |

## images
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| userId         | integer   | not null, foreign key | 
| businessId     | integer   | not null, foreign key | 
| imgUrl         | varChar | not null              |