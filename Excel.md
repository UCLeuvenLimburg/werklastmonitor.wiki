Voorbeeldje van [dit](https://thewebspark.com/2018/05/13/how-to-access-excel-sheets-data-using-node-js/)

Zou xlsx, xls, ods en csv moeten ondersteunen.

```JavaScript
<style>

</style>

<template>
  <div id="app">
    <div>
      <h2>Select an Office Excel or LibreOffice Calc file</h2>
      <input type="file" accept=".xls,.xlsx,.ods" @change="onFileChange">
    </div>
  </div>
</template>

<script>
import XLSX from 'xlsx'
export default {
  name: 'upload',
  data: function () {
    return {
      image: '' }
  },

  methods: {
    onFileChange: function onFileChange (e) {
      var files = e.target.files || e.dataTransfer.files
      if (!files.length) { return }
      this.parseSheet(files[0])
    },
    parseSheet: function parseSheet (file) {
      var reader = new FileReader()
      var rABS = true // true: readAsBinaryString ; false: readAsArrayBuffer
      reader.onload = function (e) {
        var data = e.target.result
        if (!rABS) data = new Uint8Array(data)
        const workbook = XLSX.read(data, {type: rABS ? 'binary' : 'array', cellDates: true})
        const sheetnamelist = workbook.SheetNames
        var opdrachten = XLSX.utils.sheet_to_json(workbook.Sheets[sheetnamelist[0]])
        for (var i = 0; i < opdrachten.length; i++) {
          opdrachten[i].Begindatum.setHours(opdrachten[i].Begindatum.getHours() + 2)
          opdrachten[i].Einddatum.setHours(opdrachten[i].Einddatum.getHours() + 2)
        }
        console.log(opdrachten)
        console.log('De eerste opdrachtnaam is ' + opdrachten[1].Opdracht)
      }
      if (rABS) reader.readAsBinaryString(file); else reader.readAsArrayBuffer(file)
    } } }
</script>

```