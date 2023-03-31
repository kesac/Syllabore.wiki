## Basic Character Customization
Each ```NameGenerator``` uses a ```SyllableProvider``` internally. You can specify the characters (_graphemes_) to use in name generation by supplying your own ```SyllableProvider```:
```csharp
var p = new SyllableProvider()
        .WithVowels("ae")
        .WithConsonants("strmnl");

var g = new NameGenerator().UsingProvider(p);     
```
Or in a more compact way:
```csharp
var g = new NameGenerator()
        .UsingProvider(x => x
            .WithVowels("ae")
            .WithConsonants("strmnl"));     
```
This example will create names like:
```
Lena
Salna
Rasse
```

## Consonant Positioning
You can identify consonants to be used in the leading or trailing positions as follows:
```csharp
var g = new NameGenerator()
        .UsingProvider(x => x
            .WithVowels("ae")
            .WithLeadingConsonants("str")
            .WithTrailingConsonants("mnl"));
```
This new generator cannot produce the name `Rasse` (because the consonant 's' is only defined as a leading consonant) or `Lena` (because the consonant "L" is only defined as a trailing consonant).

## Changing Grapheme Weights
You can add weights to vowels and consonants to influence how frequently they are used in syllables:
```csharp
var g = new NameGenerator()
        .UsingProvider(x => x
            .WithVowels("a").Weight(4)
            .WithVowels("e").Weight(1)
            .WithLeadingConsonants("str"));
```
In this example, the vowel 'a' will appear 4 times more likely than an 'e'.


## Sequences
In Syllabore, clusters are sequences. Vowel sequences or consonant sequences can be defined directly through a syllable provider and have a chance of being substituted in for a normal vowel or consonant: 
```csharp
var g = new NameGenerator()
        .UsingProvider(x => x
            .WithVowels("ae")
            .WithVowelSequences("ou", "ui")
            .WithLeadingConsonants("str")
            .WithLeadingConsonantSequences("wh", "fr")
            .WithTrailingConsonants("mnl")
            .WithTrailingConsonantSequences("ld","rd"));

```
Note that probabilities can be controlled. There is an example of this further down.

This example is the same as the previous one except it uses context-aware calls to `Sequences()`:
```csharp
g = new NameGenerator()
    .UsingProvider(x => x
        .WithVowels("ae").Sequences("ou", "ui")
        .WithLeadingConsonants("str").Sequences("wh", "fr")
        .WithTrailingConsonants("mnl").Sequences("ld", "rd"));
```

## Probabilities
The NameGenerator also allows you to define how often sequence substitution occurs, how often leading or trailing consonants occur, etc:
```csharp
var g = new NameGenerator()
        .UsingProvider(x => x
            .WithVowels("ae")
            .WithLeadingConsonants("str")
            .WithTrailingConsonants("mnl")
            .WithProbability(x => x
                .LeadingConsonantExists(1.0)
                .TrailingConsonantExists(0.20)));
```
In this example, the name generator will use syllables that always have a leading consonant, but only have a trailing one 20% of the time.
