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
A syllable consists of:
 * A vowel (_nucleus_)
 * An optional consonant before the vowel (_onset_)
 * An optional consonant after the vowel (_coda_)

When tailoring the characters used in name generation, you can specify the consonants occurring before a vowel separately from the ones that occur after a vowel.

This is again done by configuring the ```SyllableProvider``` of a ```NameGenerator```:
```csharp
var g = new NameGenerator()
        .UsingProvider(x => x
            .WithVowels("ae")
            .WithLeadingConsonants("str")
            .WithTrailingConsonants("mnl"));
```
In this example, the characters `s` `t` `r` can start a syllable while the characters `m` `n` `l` can end a syllable. Calling ```Next()``` on this generator will produce names like:
```
Sara
Taen
Ralte
```

Note that in Syllabore, _onsets_ are called _leading consonants_ and _codas_ are called _trailing consonants_.

## Clusters/Sequences
 * A syllable's _nucleus_ or vowel can be a *cluster* of more than character (eg. "team", "rain", "look")
 * Similarly, an _onset_ or _leading consonant_ can be a cluster (eg. "chat", "wheel", "shot")
 * Finally, a _coda_ or _trailing consonant_ can be a cluster (eg. "beach", "mark", "tell")

In Syllabore, _clusters_ are called _sequences_ and you can define them separately from normal vowels and consonants if you wish to use them:
```csharp
var g = new NameGenerator()
        .UsingProvider(x => x
            .WithVowels("ae")
            .WithLeadingConsonants("str")
            .WithTrailingConsonants("mnl")
            .WithVowelSequences("ou", "ui") // aka vowel clusters
            .WithLeadingConsonantSequences("wh", "fr") // aka onset clusters
            .WithTrailingConsonantSequences("ld","rd")); // aka coda clusters
```
Or in a more compact way:
```csharp
var g = new NameGenerator()
        .UsingProvider(x => x
            .WithVowels("ae").Sequences("ou", "ui")
            .WithLeadingConsonants("str").Sequences("wh", "fr")
            .WithTrailingConsonants("mnl").Sequences("ld", "rd"));
```
Calling ```Next()``` on this generator will produce names like:
```
Soura
Tesard
Raldren
```

## Character Frequency
 * Adjusting character frequency helps fine-tune name generator output
 * Increasing a character's _weight_ increases the frequency it appears
 * By default, all characters have the same weight of 1

To adjust a character's weight, call ```Weight(int)``` when you declare characters through your ```SyllableProvider```:
```csharp
var g = new NameGenerator()
        .UsingProvider(x => x
            .WithVowels("a").Weight(4)
            .WithVowels("e").Weight(1)
            .WithLeadingConsonants("str"));
```
In this example, the name generator will use vowel ```a``` 4 times more likely than an ```e```.

### Tip❕
 * Weights are used instead of percentages because it is easier to see ratios between characters
 * If you want to use percentages, just make sure your weights add up to 100
 * For example, if you want vowel ```a``` to be chosen 80% of the time and ```e``` 20% of the time, set their weights to 80 and 20 respectively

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
