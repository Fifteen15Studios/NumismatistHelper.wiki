# Description

Holds a list of pages in books.

**NOTE: This is still in development and may change**

# Fields
* `ID` - BigInt(20) (UNSIGNED) (PRIMARY KEY)
* `BookID` - BigInt(20) (UNSIGNED) (NOT NULL)
* `PageNum` - Int(10) (UNSIGNED) (NOT NULL)

# Field Descriptions

* `ID` - Unique identifier for this page
* `BookID` - Unique ID of the book that this page is in
  * REFERENCES: `Books.ID`
* `PageNum` - What page number it is in the book (e.g. 1 for the first page of a book)

# Related Tables

[Books](https://github.com/Fifteen15Studios/NumismatistHelper/wiki/Database:-Books-Table) - Books that this page can be in.

[PageSlots](https://github.com/Fifteen15Studios/NumismatistHelper/wiki/Database:-PageSlots-Table) - Slots that can be in this book.