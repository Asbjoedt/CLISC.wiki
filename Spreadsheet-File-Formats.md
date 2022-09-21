# CLISC accepted file formats
| Method  | Input file formats | Output file formats |
| ------------- | ------------- | ------------- |
| Count  | .gsheet, .fods, .numbers, .ods, .ots, .xla, .xlam, .xls, .xlsb, .xlsm, .xlsx (Transitional and Strict), .xlt, .xltm, .xltx  | |
| Convert| .fods, .ods, .ots, .xls, .xlsb, .xlsm, .xlsx (Transitional and Strict), .xlt, .xltm, .xltx   | .xlsx (Transitional) |
| Compare | .xls, .xlsm, .xlsx (Transitional and Strict), .xlt, .xltm, .xltx |  |
| Archive  | .xlsx (Transitional)  | .xlsx (Strict), .ods |

# CLISC unaccepted file formats
## Conversion
* .xla and .xlam are Microsoft Excel Add-in files and cannot contain worksheet cell information. Therefore, they are excluded from conversion but will be copied to the new archive directory, if archiving is selected.
* .gsheet is only a hyperlink to the file in cloud Google Sheets and cannot be processed. Instead, you receive an alert to manually handle the identified spreadsheet. They will not be copied to the archive directory, if archiving is selected.
* .numbers is a file format used in the Apple Numbers spreadsheet application, which is an app specific for the macOS and iOS operating systems. I have no experience with the Apple ecosystem and I won't spend time on finding a solution at the moment. However, they will be copied to the archive directory, if archiving is selected.
* .csv, .tsv and .xml may be used to store data originated from or being used in a spreadsheet app, but they may also be used as datasets or tables used in other contexts. Therefore, it is impractical to assume they are spreadsheets. They will not be copied, if archiving is selected.
* .123, .wks, .wk1, .wk2, .wk3, .wk4, .dif and .sxc were used by deprecated spreadsheet apps. These apps have been deprecated for over a decade and in most cases for much longer. They are not even included in the counting and they will not be copied, if archiving is selected.

If you don't agree with the above assessments, [create an issue](https://github.com/Asbjoedt/CLISC/issues).

# List of spreadsheet file formats

* **Office Open XML (Excel) file formats:** .xlam, .xlsb, .xlsm, .xlsx, .xltm, .xltx
* --> .xlam | Office Open XML Macro-Enabled Add-In | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1427) | [Wikidata](https://www.wikidata.org/wiki/Q60342714)
* --> .xlsb | Office Open XML Binary Spreadsheet | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1387) | [Wikidata](https://www.wikidata.org/wiki/Q66759528)
* --> .xlsm | Office Open XML Macro-Enabled Spreadsheet | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1232) | [Wikidata](https://www.wikidata.org/wiki/Q16683501)
* --> .xlsx | Office Open XML Spreadsheet (Transitional and Strict conformance) | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=940) | [Wikidata](https://www.wikidata.org/wiki/Q26207712)
* ----> .xlsx | Office Open XML Spreadsheet (Transitional conformance) | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=940) | [Wikidata](https://www.wikidata.org/wiki/Q26207808)
* ----> .xlsx | Office Open XML Spreadsheet (Strict conformance) | [PUID](https://www.nationalarchives.gov.uk/PRONOM/) | [Wikidata](https://www.wikidata.org/wiki/Q112596194)
* --> .xltm | Office Open XML Macro-Enabled Spreadsheet Template | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1426) | [Wikidata](https://www.wikidata.org/wiki/Q60342641)
* --> .xltx | Office Open XML Spreadsheet Template | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1390) | [Wikidata](https://www.wikidata.org/wiki/Q66759537)
* **OpenDocument file formats:** .fods, .ods, .ots
* --> .fods | OpenDocument Flat XML Spreadsheet | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=listReport) | [Wikidata](https://www.wikidata.org/wiki/Q105855298)
* --> .ods | OpenDocument Spreadsheet | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1038) | [Wikidata](https://www.wikidata.org/wiki/Q29167476)
* --> .ots | OpenDocument Spreadsheet Template | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1038) | [Wikidata](https://www.wikidata.org/wiki/Q184473)
* **Google Sheets file formats:** .gsheet
* --> .gsheet | Google Sheeet | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1880) | [Wikidata](https://www.wikidata.org/wiki/Q28757918)
* **Apple Numbers file formats:** .numbers
* --> .numbers | Numbers Spreadsheet | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=1626) | [Wikidata](https://www.wikidata.org/wiki/Q34275169)
* **Delimiter separated file formats:** .csv, .tsv
* --> .csv | Comma-Separated Values | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=179) | [Wikidata](https://www.wikidata.org/wiki/Q935809)
* --> .tsv | Tabular-Separated Values | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=45) | [Wikidata](https://www.wikidata.org/wiki/Q3513566)
* **Markup language file formats:** .xml
* --> .xml | eXtensible Markup Language | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=638) | [Wikidata](https://www.wikidata.org/wiki/Q2115)
* **Legacy Excel file formats:** .xla, .xls, .xlt
* --> .xla | Legacy Microsoft Excel Spreadsheet Add-In | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=179) | [Wikidata](https://www.wikidata.org/wiki/Q51800130)
* --> .xls | Legacy Microsoft Excel Spreadsheet | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=684) | [Wikidata](https://www.wikidata.org/wiki/Q60886160)
* --> .xlt | Legacy Microsoft Excel Spreadsheet Template | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=44) | [Wikidata](https://www.wikidata.org/wiki/Q66759540)
* **Other legacy file formats**: .123, .wks, .wk1, .wk2, .wk3, .wk4, .dif, .sxc
* --> .123, .wks, .wk1, .wk2, .wk3, .wk4 | Lotus 1-2-3 | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=listReport) | [Wikidata](https://www.wikidata.org/wiki/Q60342714)
* --> .dif | VisiCalc Data Interchange Format | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=72) | [Wikidata](https://www.wikidata.org/wiki/Q5227180)
* --> .sxc | OpenOffice 1.0 Spreadsheet (Sun XML Calc) | [PUID](https://www.nationalarchives.gov.uk/PRONOM/Format/proFormatSearch.aspx?status=detailReport&id=746) | [Wikidata](https://www.wikidata.org/wiki/Q29944551)

## Microsoft VBA Office spreadsheet file formats
[Another list](https://docs.microsoft.com/en-us/office/vba/api/excel.xlfileformat) by Microsoft, which describes the file formats they accept in VBA programming language when using Excel to transform spreadsheets to another file format.