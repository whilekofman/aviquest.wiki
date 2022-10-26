# MongoDB Database Schema

## **User**

| User           | Data Type | Details                   |
| -------------- | --------- | ------------------------- |
| username       | string    | required, min: 6, max: 30 |
| email          | string    | required                  |
| hashedPassword | string    | required  min: 6, max: 30 |
| health         | Object    | required                  |
| attack         | int       | required, default: 5      |
| points         | int       | required, default: 0      |
| tasks          | array     | required, default: [ ]    |
| items          | array     | required, default: [ ]    |
| equipment      | array     | required, default: [ ]    |
| quest          | Object    |                           |
| equipment      | array     | required, default: [ ]    |
| imageUrl       | string    |                           |
| created_at     | datetime  | required                  |
| updated_at     | datetime  | required                  |

* health: {currenthp: int, maxhp: int}
* tasks: [task_Obj1, task_Obj2, task_Obj3]
* items: [item_Obj1, item_Obj2, item_Obj3, ...]
* quest: quest_Obj
* equipment: [item_Obj1(helmet), item_Obj2(weapon), item_Obj3(armor), item_Obj4(pants)]

***

## **Task**

| Task       | Data Type | Details                  |
| ---------- | --------- | ------------------------ |
| title      | string    | required, primary key    |
| body       | string    |                          |
| isComplete | string    | required, default: false |
| difficulty | int       | required, default: 1     |
| created_at | datetime  | required                 |
| updated_at | datetime  | required                 |

***

## **Quest**

| Quest       | Data Type | Details  |
|-------------|-----------|----------|
| title       | string    | required |
| description | string    | required |
| reward      | Object    | required |
| monster     | Object    | required |
| timeFrame   | integer   | required |
| text        | string    | required |
| created_at  | datetime  | required |
| updated_at  | datetime  | required |

* reward: {coin: int, item: item_Obj}

***

## **Item**

| Item        | Data Type | Details              |
| ----------- | --------- | -------------------- |
| name        | string    | requried             |
| description | string    | required             |
| attack      | integer   | required             |
| health      | integer   | required             |
| imageUrl    | string    | required             |
| rarity      | integer   | required, default: 1 |
| price       | integer   | required             |
| created_at  | datetime  | required             |
| updated_at  | datetime  | required             |
