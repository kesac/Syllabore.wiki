## Overview
This guide covers how to:
 * Tailor the characters used in name generation
 * Control consonant positioning
 * Use clusters or sequences
 * Adjust grapheme weights
 * Fine-tune syllable generation probabilities

## Basics
 * A ```SyllableProvider``` is responsible for creating syllables
 * A ```NameGenerator``` is responsible for creating names

To tailor the characters in name generation, configure the ```SyllableProvider``` of a ```NameGenerator```:
```csharp
var p = new SyllableProvider()
        .WithVowels("ae")          // Future syllables will only use these vowels
        .WithConsonants("strmnl"); // Future syllables will only use these consonants

var g = new NameGenerator().UsingProvider(p);     
```
Or in a more compact way:
```csharp
var g = new NameGenerator()
        .UsingProvider(x => x 
            .WithVowels("ae")
            .WithConsonants("strmnl"));     
```
Calling ```Next()``` on this generator will produce names like:
```
Lena
Salna
Rasse
```
Names from this generator will only ever have the characters `a` and `e` for vowels, and the characters `s` `t` `r` `m` `n` and `l` for consonants.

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
