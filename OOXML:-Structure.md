# Structure of an OOXML spreadsheet

![https://www.todaysoftmag.com/article/848/getting-started-with-openxml](http://www.todaysoftmag.ro/tsm/images/articles/tsm22/a32.png)

**Source**
* [Getting started with OpenXML](https://www.todaysoftmag.com/article/848/getting-started-with-openxml)

# Data types
* **Boolean**, serialized in XML as "b"
* **Date**, serialized in XML as "d"
* **Error**, serialized in XML as "e"
* **InlineString**, serialized in XML as "InlineStr"
  - Type used if string should not be stored in the SharedStringTable
* **Number**, serialized in XML as "n"
* **SharedString**, serialized in XML as "s"
  - A deduplicated string value that can be used by multiple cells
* **String**, serialized in XML as "str"
  - Type used when cell contains formula

# Encoding
Conformant OOXML spreadsheets must be encoded in UTF-8 or UTF-16.

# Standards
* [ISO/IEC 29500-1:2016 - Part 1: Fundamentals and Markup Language Reference](https://www.iso.org/standard/71691.html)
* [ISO/IEC 29500-2:2021 - Part 2: Open packaging conventions](https://www.iso.org/standard/77818.html)
* [ISO/IEC 29500-3:2015 - Part 3: Markup Compatibility and Extensibility](https://www.iso.org/standard/65533.html)
* [ISO/IEC 29500-4:2016 - Part 4: Transitional Migration Features](https://www.iso.org/standard/71692.html)