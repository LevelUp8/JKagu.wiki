## Let us load simple fragment of a html text:

![JKagu initial state](http://jkagu.tk/assets/images/JKagu-how-it-looks.png)



## Find all the rows that contains `<li>`:
![After search](http://jkagu.tk/assets/images/JKagu-Search-by-word.png)


## Using Advanced select:

If you use advanced select you can filter by complex criteria:
* select row where row has 'AAA' 'BBB' 'CCC' -- row must have all this 3 words
* select row+2 where row has 'AAA' -- show row + 2 rows below that have AAA
* remove row where row has 'AAA' 'BBB' 'CCC' -- show row that does not have all 3 words
* select row where row start 'AAA' -- trimmed row must start with AAA 
* remove row where row end 'AAA' -- trimmed row must not end with AAA
* select row unique -- get the unique rows

## Using Select Lines:

If you choose Select Lines from the select drop down then you will see "from" and "to" text fields.
The idea of this select is to get all the rows between the line which the "from" string is until the lines which the "to" string is. It is useful functionality when you have repetitive group of rows that you want to select from the whole text based on the element
present in the first row and another element in the last of this group.

## Using Remove Lines:

Remove all the lines between the lie which has "from" sting until the line which has "to" string.
This way you can remove repetitive groups of rows that you don't need from the text.
