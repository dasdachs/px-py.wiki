# Px file

> Px is a standard format for statistical files used by a large number of statistical offices.
> www.scb.se

`px` files are used by a variety of statistical offices, including the statistics office of Sweden, Finland and Slovenia.

> The Px-format contains metadata (varialbe texts, codes, sources, date, etc.) and data. It can manage multi-dimensional data.
> www.scb.se

You can find the full specs on the [Statistics Sweden’s website](https://www.scb.se/en/services/statistical-programs-for-px-files/px-file-format/)

Table of content:
- [General](#general)
- [Mandatory keywords](#mandatory-keywords)

## General

> PX-files consist of keywords that describes the contents or the data cube. Some keywords are mandatory while some are optional.
> Some keywords have an language option and some keywords have a sub key and there is always at least one value specified for a keyword.
> PX-file format specification AXIS-VERSION 2013

### Common

- `px` file consist of **key-value** pairs
- key-value (**records**) pairs are separated by a semicolon `;`, example`CHARSET="ansi";`
- keywords and values are separated by an equal sign `=`, example`AXIS-VERSION="2010";`
- long _records_ are divided into several lines, that is why _newlines should be ignored_
- _values_ are separated by a `comma`, `space`, `tabulator`
- the delimiters can be used interchangeably
- data that is missing is stored as one, two, three, four, five or six dot, example: `DATA=45862.593201 48392.551221 "...";`

### Structure

- the file is divided into the **metadata** and **data** part
- the first part it the _metadata_
- the _data_ part starts after the keyword `DATA`
- `DATA` keyword is mandatory and is places at the end of the file (see keyword for details)
- if `CHARSET` is missing all texts are in DOS text (see the keyword for details)
- the file must contain a `TITLE` or a `DESCRIPTION` keyword (see the keyword for details)
- the file must contain a `HEADING` keyword or `STUB` keywords (see the keyword for details)


### Keywords

In a single _record_ pair:

- the keyword is **mandatory**, example`TITLE="Gross domestic product by MEASURES and YEAR";`
- language, written immediately after within square brackets, is **optional**, example`TITLE[sl]="Bruto domači proizvod po: MERITVE, LETO";`
- the sub key is optional, written within parentheses, is written after language if present otherwise it is written after the keyword, example: `VALUES[en]("YEAR")="1995","1996","1997";`

### Values

In a single _record_ pair:

-  **values** are mandatory, example: `COPYRIGHT=YES;`
- the values come after the equal, example`DATABASE="SI-STAT";`
- if there are multiple values, they are written within, example`LANGUAGES="en","sl";`
- if there is only one value, the value quotations can be, example`DECIMALS=6;`

If the values has to be divided up into several lines, this should be done after a comma and not within the value name. See also the key word TIMEVAL.


## Mandatory keywords

### Data

> All data cells for the table. The key word DATA must be placed at the end of the file. Decimals The number of decimals in the table cells.

### Heading

The dimension of the data.

The file has to have at least the `heading` or the [stub](#stub) keyword.

### Matrix

The name of the matrix (the data).

### Stub

See [heading](#heading).

### Subject-area

The name of the subject area in plain text. Max 5 characters in old versions of PC-Axis.

### Title

The title of the table, reflecting its contents and variables. Not needed if the file contains DESCRIPTION, in that case the text belonging to description is used. 

### Units

The unit for the `datacells`, e.g. `UNITS="kg";` When there is a `CONTVARIABLE` the keyword UNITS takes an index and is repeated for every value for the contents variable. UNITS("value")="tons".

### Values

The keyword VALUES must occur once for each variable in the table, to identify the data. It is followed by the variable name in parentheses, within quotation marks. The values will be in the same order as in the stub and heading, respectively. They are within quotation marks and separated by commas. Each value name must not exceed 256 characters (before 2002 only 100 chars). 