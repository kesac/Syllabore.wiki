## Transformations
A ```NameTransformer``` can be used to apply a transformation to a name during the generation process. This is optional and a vanilla ```NameGenerator``` will not have one by default.

Here's an example of transforming names to have specific suffixes:
```csharp
var t = new NameTransformer()
         .WithTransform(x => x.AppendSyllable("gard"))
         .WithTransform(x => x.AppendSyllable("llia"));

var g = new NameGenerator()
        .UsingTransformer(t)
        .UsingSyllableCount(1, 2);
```
Or in a more compact way:
```csharp
var g = new NameGenerator()
        .UsingTransformer(x => x
            .WithTransform(x => x.AppendSyllable("gard"))
            .WithTransform(x => x.AppendSyllable("llia")))
        .UsingSyllableCount(1, 2);
```
This produces names like:
```
Togard
Heshigard
Vallia
```
(In the example, you'll notice we made a call to ```UsingSyllableCount()```. This call set the minimum syllable count to 1 and maximum to 2. The default syllable count in **Syllable** is 2 for both minimum and maximum.)