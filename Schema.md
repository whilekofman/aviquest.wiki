# MongoDB Database Schema

## **User**

| User           | Data Type | Details                   |
| -------------- | --------- | ------------------------- |
| username       | string    | required, min: 6, max: 30 |
| email          | string    | required                  |
| hashedPassword | string    | required  min: 6, max: 30 |
| health         | int       | required, default: 10     |
| attack         | int       | required, default: 5      |
| points         | int       | required, default: 0      |
| tasks          | array     | required, default: [ ]    |
| items          | array     | required, default: [ ]    |
| quest          | array     | required, default: [ ]    |
| created_at     | datetime  | required                  |
| updated_at     | datetime  | required                  |

***

## **Task**

| Task       | Data Type | Details                  |
| ---------- | --------- | ------------------------ |
| title      | string    | required, primary key    |
| body       | string    |                          |
| isComplete | string    | required, default: false |
| difficulty | int       | required, default: easy  |
| user       | Schema    | required, ref: User      |
| created_at | datetime  | required                 |
| updated_at | datetime  | required                 |

***

## **Quest**

| Quest       | Data Type | Details  |
|-------------|-----------|----------|
| title       | string    | requried |
| description | string    | required |
| reward      | Object    | required |
| type        | string    | required |
| timeFrame   | integer   | required |
| created_at  | datetime  | required |
| updated_at  | datetime  | required |

***

## **Item**

| Item        | Data Type | Details              |
| ----------- | --------- | -------------------- |
| name        | string    | requried             |
| description | string    | required             |
| attack      | integer   | required             |
| imageUrl    | string    | required             |
| rarity      | integer   | required, default: 1 |
| created_at  | datetime  | required             |
| updated_at  | datetime  | required             |
