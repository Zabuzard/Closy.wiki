# Overview
**Closy** is a simple library for efficient nearest neighbor computations. It is designed generic and can be used with **any class** that defines a [metric](https://en.wikipedia.org/wiki/Metric_(mathematics)).

It is able to compute the nearest neighbor to a given point, as well as retrieving the k-nearest neighbors and also all neighbors within a given range. The corresponding methods are:
* `Optional<E> getNearestNeighbor(E point)`
* `Collection<E> getKNearestNeighbors(E point, int k)`
* `Collection<E> getNeighborhood(E point, double range)`

# Requirements
* Requires at least **Java 9**

# Getting started
1. Integrate **Closy** into your project. Download the `jar` from the [release section](https://github.com/ZabuzaW/Closy/releases).
2. Create an implementation of `Metric<E>` for your custom `E` objects
3. Create an algorithm using `NearestNeighborComputations#of(Metric<E>)`
4. Add your objects to the algorithm using `NearestNeighborComputation#add(E)`
5. Execute nearest neighbor computations using the methods offered by `NearestNeighborComputation`

# Example
Consider the following simple class for points in a 2-dimensional space
```java
class Point {
    private final int x;
    private final int y;

    // constructor, getter, equals, hashCode and toString ommitted
}
```
As first step, we need to define a `Metric` that operates on `Point`. We decide for the [Euclidean distance](https://en.wikipedia.org/wiki/Euclidean_distance):
```java
class EuclideanDistance implements Metric<Point> {
    @Override
    public double distance(Point a, Point b) {
        return Math.sqrt(Math.pow(b.getX() - a.getX(), 2)
            + Math.pow(b.getY() - a.getY(), 2));
    }
}
```
Next, we create an algorithm using this metric and then add some points to it:
```java
var metric = new EuclideanDistance();
var algo = NearestNeighborComputations.of(metric);

algo.add(Point.of(1, 2));
algo.add(Point.of(5, 7));
algo.add(Point.of(-10, 4));
algo.add(Point.of(9, 8));
algo.add(Point.of(3, 3));
```
Finally, we use the methods provided by `NearestNeighborComputation` to compute some nearest neighbors:
```java
var point = Point.of(4, 2);
Optional<Point> neighbor = algo.getNearestNeighbor(point);          // (3, 3)
Collection<Point> neighbors = algo.getKNearestNeighbors(point, 3);  // [(3, 3), (1, 2), (5, 7)]
Collection<Point> neighborhood = algo.getNeighborhood(point, 3.5);  // [(1, 2), (3, 3)]
```