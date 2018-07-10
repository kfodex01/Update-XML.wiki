This program was created to allow the creation of XML from an Excel document using the criteria I was given from a third party vendor. This vendor was maintaining a database where all data-points either had a one-to-one relationship with the "Main Category", or a one-to-one relationship with the "Sub-Category" (the main category has a one-to-many relationship with sub categories).

The program works like this.

1. Create an Excel spreadsheet. One of the columns should have a heading in the first row that says "Main Category". The spreadsheet can also contain a column with a heading "Sub-Category" (the sub category isn't required, but the program will ask if it is supposed to be missing)
2. The program will create one XML for each additional column in the spreadsheet. Blank cells in a labeled column are ignored.

Quick note: If you look at the output generated from this program, it may seem strange that each column gets its own file. I would agree, but this is what was requested by the vendor.
