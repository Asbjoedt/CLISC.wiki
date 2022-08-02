### Structure of an OOXML spreadsheet

![https://www.todaysoftmag.com/article/848/getting-started-with-openxml](http://www.todaysoftmag.ro/tsm/images/articles/tsm22/a32.png)

**Source**
* [Getting started with OpenXML](https://www.todaysoftmag.com/article/848/getting-started-with-openxml)


### Code examples

Writing code in C# with Open XML SDK.

**Find names of all worksheets**
```
using System;
using DocumentFormat.OpenXml.Packaging;
using DocumentFormat.OpenXml.Spreadsheet;

using (SpreadsheetDocument spreadsheet = SpreadsheetDocument.Open(filepath, false))
{
    Sheets allSheets = spreadsheet.WorkbookPart.Workbook.Sheets;
    foreach (Sheet aSheet in allSheets)
    {
        Console.WriteLine(aSheet.Name);
    }
}
```