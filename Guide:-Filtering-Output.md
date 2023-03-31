## Filtering Output
You can use a ```NameFilter``` to prevent specific substrings or patterns from occurring during name generation. Filters are optional and a vanilla ```NameGenerator``` will not have one by default.

Here is an example to avoid awkward sounding consonant endings, sequences of 3 or more identical letters, and sequences of 4 or more consonants.
```csharp
var f = new NameFilter()
        .DoNotAllowEnding("j","p","q","w")
        .DoNotAllowPattern(@"(\w)\1\1")
        .DoNotAllowPattern(@"([^aeiouAEIOU])\1\1\1");

var g = new NameGenerator().UsingFilter(f);
```
Or in a more compact way:
```csharp
var g = new NameGenerator()
        .UsingFilter(x => x
            .DoNotAllowEnding("j","p","q","w")
            .DoNotAllowPattern(@"(\w)\1\1")
            .DoNotAllowPattern(@"([^aeiouAEIOU])\1\1\1"));
```
A ```NameGenerator``` using this filter will _not_ produce names like "Rukaaa" or "Tesoj".