## Let us load simple fragment of a html text:

![JKagu initial state](http://jkagu.tk/assets/images/JKagu-how-it-looks.png)

Replace all occurrences of the symbols `p>` for each rows that have them with number 12345
![Replace all occurances](http://jkagu.tk/assets/images/JKagu-replace-all-occurrences.png)

All the possible replace techniques for now:
* **All word occurrences** -> Replace **every** occurrence of the _Change from:_ **word for replacement** _to:_ **replacing word** in the row
* **First word occurrence** -> Replace **first** occurrence in every row of the _Change from:_ **word for replacement** _to:_ **replacing word**
* **Last word occurrence** -> Replace **last** occurrence in every row of the _Change from:_ **word for replacement** _to:_ **replacing word**
* **Remove start to end of row** -> **Remove** from each row string which start with **word for replacement** and end **replacing word**
* **Change row containing** -> Replace **whole row** which contains _Change from:_ **word for replacement** _to:_ **replacing word**
* **Split to new rows on word** -> **Split every row** which contains _Change from:_ **word for replacement** and adds at the end _to:_ **replacing word**
* **All content in one row** -> Merge all of the rows in one row with separator _to:_ **replacing word**
* **Add to start of each row** -> Add to the start of each row _to:_ **replacing word**
* **Add to end of each row** -> Add to the end of each row _to:_ **replacing word**