This .NET library offers useful extension methods to collections and specific types.

<h3>Collection extension methods</h3>
<ul>
<li>`ArgMaxValue` and `ArgMinValue`: Implementations of the known mathematics functions. They extend a collection of indices of type `I` and take a function `Func<I, V>` which maps indices to values `V`, which must be comparable, i.e. implementing `IComparable<V>`. They return `I?` which is null if the collection is empty or the index where the value becomes maximum or minimum respectively.</li>
</ul>
