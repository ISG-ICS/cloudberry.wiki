This page records some mistakes or problems we encountered during the development. 

## Be very careful when using `Mutable` object

Consider the example below.
```
val m = scala.collection.mutable.Map[String, Integer]("a" -> 1, "b" -> 2, "c" -> 3)
val n = m.filter{ p => p._2 > 1}
m.clear()
m ++= n
```
We want to retain all pairs whose value is greater than 1. The expected result of `m` would be `Map("b" -> 2, "c" -> 3)`. However, if you run the code, the actual output is `Map.Empty`!

If you have to use **Mutable** object and are trying to retrieve a subset of it, convert the object to Immutable first and then do operations. For the example above, the right way is
```
val m = scala.collection.mutable.Map[String, Integer]("a" -> 1, "b" -> 2, "c" -> 3)
val n = m.toMap.filter{ p => p._2 > 1}
m.clear()
m ++= n
```