Voorbeeldje van [dit](https://thewebspark.com/2018/05/13/how-to-access-excel-sheets-data-using-node-js/)

Zou xlsx, xls, ods en csv moeten ondersteunen.

```JavaScript
const http = require('http');
const XLSX = require('xlsx');

const workbook = XLSX.readFile('test.xlsx', {cellDates:true});
const sheetnamelist = workbook.SheetNames;


var opdrachten = XLSX.utils.sheet_to_json(workbook.Sheets[sheetnamelist[0]]);

for (var i = 0; i < opdrachten.length;i++) {
  opdrachten[i].Begindatum.setHours(opdrachten[i].Begindatum.getHours() + 2 );
  opdrachten[i].Einddatum.setHours(opdrachten[i].Einddatum.getHours() + 2 );
}

console.log(opdrachten);


console.log("De eerste opdrachtnaam is " + opdrachten[1].Opdracht);

http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/html'});
  res.end("Hoi");
}).listen(8080); 
```