# data-cleaning-and-transformation-assign
1 a. Missing values in a price column
     select price column,then find and select ,go to special click blanks,to obtain 3 blank values
     to find the median =MEDIAN(D2:D35) then fill the empty space
1 b.Missing values in a category column
     select category column then find and select ,go to special click blanks,to obtain 4 blank values
     missing categories can be identifies using product name
2 a.identify inconsistent capitalization in the product name column to obtain 3 products such as laptop,smartphone,headphones
    use find and replace to correct those incorrect products
2 b. In category column found the Electroni its the error
    use find and replace Electroni is replaced by the Electronics
3 a. Removing duplicates
 found 3 duplicates in the product id column 
 go to data then click remove duplicates then remove duplicates
4 a. create new 2 columns man-date and country code 
use text to columns to seperate the product id (splitting )
4 b. create a new column named Product Brand
used the formula =C2&" "&B2
5 a. select the price column and go to general then clicks the currency
5 b. select man-date column go to format cells,choose custom 
6 a. select price column then choose conditional formatting select databars choose suitable color
6 b.select category columns choose conditioal formatting select highlighted cells rules then click text that contains entered Electronics selected highlight color
