Tables are simply large Strings. Use the `ASCIITable` class to configure the table, 
and `toString()` to convert it to a String.

The first thing you need to do when using ASCIITable is to ensure that your data is in the correct format.
- Headers of the table are in a `String[]` array. Headers go left to right.
- Data of the table is in a 2D `String[][]` array, in the format `array[row][column]`. Newlines **are** allowed inside the data.

## Usage

To use the `ASCIITable` class, first call the static method `ASCIITable#fromData(String[] headers, String[][] data)`. This creates an `ASCIITable` instance which you can configure in-line. Once configured, simply call the `ASCIITable#toString()` method, which returns the table as a `String`. 

A simple example might be: 

```java
String[] headers = new String[]{"ID", "Name", "Email"};
String[][] data = new String[][]{
        {"123", "Alfred Alan", "aalan@gmail.com"},
        {"223", "Alison Smart", "asmart@gmail.com"},
        {"256", "Ben Bessel", "benb@outlook.com"},
        {"374", "John Roberts", "johnrob@company.com"},
};

ASCIITable.fromData(headers, data).toString();
```

![Output](http://i.imgur.com/nGK9MRD.png)