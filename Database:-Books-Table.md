# Description

Holds a list of books, or folders, that hold coins.

Each book can have multiple pages, and each page can have multiple slots. Examples of these are the Whitman books.

# Fields

* `ID` - BigInt(20) (UNSIGNED) (PRIMARY KEY)
* `Title` - VarChar(64) (NOT NULL)
* `Denomination` - Decimal(20,3) (UNSIGNED) (NOT NULL)
* `StartYear` - Int(10) (UNSIGNED) (NOT NULL)
* `EndYear` - Int(10) (UNSIGNED) (NOT NULL)
* `ContainerID` - BigInt(20) (UNSIGNED) (DEFAULT NULL)

# Field Descriptions

* `ID` - Unique identifier for this book
* `Title` - Tile of the book (e.g. Washington Quarts 1)
* `Denomination` - Face value of each coin inside the book
* `StartYear` - First year in the book
* `EndYear` - Last year in the book
* `ContainerID` - Unique identifier of the container that holds this book. Null if this book is not in a container.

# Related Tables

[Containers](https://github.com/Fifteen15Studios/NumismatistHelper/wiki/Database:-Containers-Table) - Containers that can hold this book

[BookPages](https://github.com/Fifteen15Studios/NumismatistHelper/wiki/Database:-BooksPages-Table) - Pages in books.
