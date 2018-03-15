# mahavirvataliya/excelheader
Welcome to the excelheader wiki!
If U want to Use This Package in your Project Then Use

`composer require mahavirvataliya/excelheader`


***

There are Two methods

`getExcelHeader($filepath,$rowno=1)`

> It will return json object of header of first sheet given as file path and if you give row no of header then it will return that row

`getAllSheetExcelHeader($filepath,$rowno=1)`

> get all headers means get header from all sheet given by row number as same to all mean return that row as json object


### if any memory exception occours
* please increase size in php ini
1. memory_limit
1. upload_max_filesize
1. post_max_size 