# Introduction

Graphs are simply large Strings. Use the `ASCIIGraph` class to configure the graph, 
and `plot()` to convert it to a String.

The first thing you need to do when using ASCIIGraph is to ensure that your data is in the form of a `double` array.
The **index** of the array corresponds to the **value on the x axis**, and the **value at the index** corresponds to the **value on the y axis**.

To use the `ASCIIGraph` class, first call the static method `ASCIIGraph#fromSeries(double[])`. This creates an `ASCIIGraph` instance which you can configure in-line. Once configured, simply call the `ASCIIGraph#plot()` method, which returns the graph as a `String`. 

The most simple example might be: 

```java
ASCIIGraph.fromSeries(new double[] { 1.0, 2.0, 3.0 }).plot()
```

# Example: Sin Wave
## Code
```java
public class Example {
    public static void main(String... args) {
        
        // The series should be an array of doubles.
        double[] sinWaveSeries = new double[120];
        
        // Calculate the Sin Wave.
        for (int i = 0; i < sinWaveSeries.length; i++)
            sinWaveSeries[i] = 15 * Math.sin(i * ((Math.PI * 4) / sinWaveSeries.length));
        
        // Plot and output the graph.
        System.out.println(ASCIIGraph.fromSeries(sinWaveSeries).withNumRows(15).plot());
    }
}
```
## Output
![Basic Example Graph](http://i.imgur.com/uiyYMfP.png) 