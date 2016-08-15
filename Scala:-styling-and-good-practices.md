## Classes, Objects and Packages

Classes and Objects should always have capitalized first letter, while the `var`s and `val`s should be lower-case. 

Scala allows classes to be in files with names other than the classname and in a folder hierarchy unlike the package (unlike Java). This gives too much flexibility and makes repositories too hard to understand for other developers and over time. We follow the Java file naming conventions for packages--it will also ensure your IDE works.

While we recommend having one class per file, sometimes this is too onerous.  If you desire multiple classes per file, keep them small and store them in the companion object.  If you won't store them in the companion object for some reason, put them at the top of the class file so we don't have hidden classes lurking at the end.

## Collections

You should prefer *immutable* collections to mutable collections.  Scala provides performant immutable collections, although [performance for any collection implementation depends on your use case](http://docs.scala-lang.org/overviews/collections/performance-characteristics.html).  However please do use mutable collections if you have a reason to.  If you intermix mutable and immutable collections, you should `import scala.collection.mutable` and `scala.collection.immutable`.  Whenever creating a collection, you should use the appropriate prefix i.e. `mutable.Map` or `immutable.List`.  The [Effective Scala guide has a good section on collections](http://twitter.github.io/effectivescala/#Collections), and covers these same ideas in more detail.

## Imports

Imports should be organized as follows.  There are three categories, and each category should be sorted and separated by an empty line.

1.  Our imports (`edu.illinois.cs.cogcomp`)
2.  Library imports (e.g. `com.typesafe`)
3.  Scala/java imports

Here is an example.

```scala 
import edu.illinois.cs.cogcomp.{ View, TextAnnotation }

import com.typesafe.config.ConfigFactory

import scala.collection.JavaConverters._
```

## `type` keyword

Avoid use of type keyword in general.  If you do use it (it might be helpful for really long types), keep it in a local scope.  If the `type` keyword is used throughout and entire class it is generally helpful only to the original author.  Type definitions should not be used in the public interface.

## Nested functions

Nested functions are great, but they should be short and they should reuse some of the scope of the method they are defined in.  Long nested functions should be made private top-level methods instead.

## Scala technologies to avoid

You should never use any of these, unless you really need it. 

1.  View bounds.  These initially seemed like a good idea, but are pretty much universally shunned by the scala community.

2.  `import scala.collection.JavaConversions._`.  Instead use `import scala.collection.JavaConverters._`.  The former supplies implicit conversions, which are generally agreed to be a bad approach.  The latter provides extension methods `.asScala` and `.asJava`, which are easy to reason about.

3.  Collections views.  These aimed to provide a lazy method of chaining collection operations.  In practice they have a number of edge cases.  To avoid intermediate collections, use `iterator` instead.

        List("Jack", "James", "Johny").iterator.zipWithIndex.toMap

4.  Do not depend on the scalaz library.  It offers category theory programming abstractions.  In practice it will prevent anyone else from being able to touch your code.

## Style guidelines 

[Here](https://github.com/databricks/scala-style-guide) is a widely followed styling guidelines. 


## Use `Seq`, instead of `List`, unless you have a reason to otherwise 
It is not recommended that methods be defined to take `List` arguments or return `List` values. Instead, use `Seq`, so that an instance of any subtype of `Seq` can be used, including `List` and `Vector`. `Seq` represents collections that have a sequential ordering. We can use the apply method to index into the collection by its ordering. If the order in which things are placed into a collections is important and duplicates should be allowed, then the `Seq` trait should be required. `Seq` tends to be used frequently in abstract methods when the algorithms are usually targeted at one of its two subclasses.

For completeness here is the type hierarchy in Scala: 
![](http://docs.scala-lang.org/resources/images/collections.immutable.png)

