[DrawSQL Diagram](https://drawsql.app/n-a-41/diagrams/to-the-moon#)

## `Users`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| firstName | varchar(25) | not null |
| lastName | varchar(25) | not null |
| email | varchar | not null, unique |
| hashedPassword | varchar | not null |
| wallet | int | not null |
| createdAt | date | not null |
| updatedAt | date | not null |

## `Watchlists`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| listName | varchar(25) | not null |
| userId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `Positions`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| symbol | varchar(25) | not null, unique |
| quantity | integer | not null |
| equity | integer | not null |
| price | integer | not null |
| userId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `BoughtOrders`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| symbol | varchar(25) | not null, unique |
| price | integer | not null |
| status | varchar(25) | not null |
| totalShares | integer | not null |
| userId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |


## `SoldOrders`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| symbol | varchar(25) | not null, unique |
| price | integer | not null |
| status | varchar(25) | not null |
| totalShares | integer | not null |
| userId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

## `Stocks`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| symbol | varchar(25) | not null, unique |
| watchListId | integer | not null, foreign key references `Watchlists` (many-to-many 
relationship) |
| userId | integer | not null, foreign key references `Users` (many-to-one relationship) |
| createdAt | date | not null |
| updatedAt | date | not null |

