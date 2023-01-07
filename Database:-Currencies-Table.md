# Description

Holds a list of currencies that have been used over time.

# Fields

* `ID` - BigInt(20) (UNSIGNED) (NOT NULL)
* `Name` - VarChar(100) (DEFAULT) NULL)
* `Abbreviation` - VarChar(10) (DEFAULT NULL)
* `Symbol` - VarChar(10) (DEFAULT NULL)
* `SymbolBefore` - Boolean (DEFAULT TRUE)

# Field Descriptions

* `ID` - Unique identifier for this currency
* `Name` - Display name of the currency
* `Abbreviation` - Unique abbreviation for this currency
* `Symbol` - Symbol for this currency (e.g. $)
* `SymbolBefore` - True if symbol should be before value, otherwise false. (e.g. $ would be true, to display $5)

# Related Tables

[CountryCurrencies](https://github.com/Fifteen15Studios/NumismatistHelper/wiki/Database:-CountryCurrencies-Table) - Connects each country to the currencies it has used. Linked by `Abbreviation`

[Coins](https://github.com/Fifteen15Studios/NumismatistHelper/wiki/Database:-Coins-Table) - A coin is of a currency. Linked by `Abbreviation`

[Bills](https://github.com/Fifteen15Studios/NumismatistHelper/wiki/Database:-Bills-Table) - A bill is of a currency. Linked by `Abbreviation`
