# Streams: Construction
```java
private List<Movie> movies;
...
public void countByDecade() {
    movies.stream(). …
```
```java
Stream.iterate(1, n -> n + 1). …
```
```java
Stream.of(2, 7, 12, 36). …
```
# Streams: Intermediate Operations
```java
Stream.iterate(1, n -> n + 1)
        .filter(n -> n % 2 == 0). …
```
```java
Stream.iterate(ONE, n -> n.add(ONE))
        .map(BigInteger::intValue). …
```
```java
Stream.iterate(1, n -> n + 1)
        .flatMap(n -> Stream.of(n, -n)). …
```
# Streams: Terminal Operations
## Processing
```java
Stream.iterate(TWO, BigInteger::nextProbablePrime)
        .limit(1_000)
        .forEach(System.out::println);
```
```java
private long fact(long n) {
    return LongStream.rangeClosed(1, n)
            .reduce(1, (a, b) -> a * b);
}
```
## Collecting
```java
movies.stream()
        .collect(Collectors.toList());
```
```java
movies.stream()
        .collect(Collectors.toMap(Movie::getTitle, Movie::getYear));
```
## Analyzing
```java
movies.stream()
        .min(Comparator.comparing(Movie::getYear));
```
```java
movies.stream()
        .collect(Collectors.groupingBy(Movie::getCountry, Collectors.counting()));
```
