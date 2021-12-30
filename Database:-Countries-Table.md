# Description

Holds a list of countries which a coin, bill, or set could be from.

# Fields

* `ID` - Unsinged BigInt (Primary key)
* `Name` - Varchar(100)

# Field Descriptions

* `ID` - Unique identifier for this country
* `Name` - String value of the name of the country

# Related Tables

CountryCurrencies - Connects this country to the currencies it has used.

Coins - A coin is from a country. Linked by `Name`
Bills - A bill is from a country. Linked by `Name`
