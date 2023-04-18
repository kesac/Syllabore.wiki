## Quick Customization
Use the ```NameGenerator``` class to generate names. For simple generators, you can supply the vowels and consonants to use through the constructor.  

```csharp
using Syllabore;

public class Program
{
    public static void Main(string[] args)
    {
        var g = new NameGenerator("ae","strml");
        Console.WriteLine(g.Next());
    }
}
```
Each call to ``Next()`` will return names like:
```
Lena
Salna
Rasse
```

This way of ```NameGenerator``` customization is convenient, but limited. For more granular control, you will want to configure ```SyllableGenerator```s directly.

## Basic Concepts
 * A ```SyllableGenerator``` is responsible for creating syllables
 * A ```NameGenerator``` is responsible for creating names
 * A ```NameGenerator``` uses a ```SyllableGenerator``` internally

To tailor characters used in name generation, supply a ```SyllableGenerator``` to your ```NameGenerator```:
```csharp
var s = new SyllableGenerator()
        .WithVowels("ae")          // Future syllables will only use these vowels
        .WithConsonants("strmnl"); // Future syllables will only use these consonants

var g = new NameGenerator(s);     
```
Names from this generator will only ever have the characters `a` and `e` for vowels, and the characters `s` `t` `r` `m` `n` and `l` for consonants.

You can also express this in a more compact way like so:
```csharp
var g = new NameGenerator()
        .UsingSyllables(x => x 
            .WithVowels("ae")
            .WithConsonants("strmnl"));     
```
Like the example in the _Quick Customization_ section, calling ```Next()``` on this generator will produce names like:
```
Lena
Salna
Rasse
```

## Consonant Positioning
If you are configuring the ```SyllableGenerator``` directly, you will have the ability to influence consonant positioning. 

Recall that a syllable consists of three parts:
 * A vowel (or _nucleus_)
 * An optional consonant before the vowel (also called an _onset_)
 * An optional consonant after the vowel (also called a _coda_)

When tailoring the characters used in name generation, you should specify the consonants occurring before and after a vowel separately:
```csharp
var g = new NameGenerator()
        .UsingSyllables(x => x
            .WithVowels("ae")
            .WithLeadingConsonants("str")    // Onsets
            .WithTrailingConsonants("mnl")); // Codas
```
In this example, the characters `s` `t` `r` can start a syllable while the characters `m` `n` `l` can end a syllable. Calling ```Next()``` on this generator will produce names like:
```
Sara
Taen
Ralte
```

In Syllabore, _onsets_ are called _leading consonants_ and _codas_ are called _trailing consonants_.

## Clusters/Sequences
 * A syllable's _nucleus_ or vowel can be a *cluster* of more than character (eg. "team", "rain", "look")
 * Similarly, an _onset_ or _leading consonant_ can be a cluster (eg. "chat", "wheel", "shot")
 * Finally, a _coda_ or _trailing consonant_ can be a cluster (eg. "beach", "mark", "tell")

In Syllabore, _clusters_ are called _sequences_ and you can define them separately from normal vowels and consonants if you wish to use them:
```csharp
var g = new NameGenerator()
        .UsingSyllables(x => x
            .WithVowels("ae")
            .WithLeadingConsonants("str")
            .WithTrailingConsonants("mnl")
            .WithVowelSequences("ou", "ui")              // Vowel clusters, separate with commas
            .WithLeadingConsonantSequences("wh", "fr")   // Onset clusters
            .WithTrailingConsonantSequences("ld","rd")); // Coda clusters
```
Or in a slightly more compact way:
```csharp
var g = new NameGenerator()
        .UsingSyllables(x => x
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
        .UsingSyllables(x => x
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
A ```NameGenerator``` will allow you to define how often specific consonants positions occur, how often sequences appear, and more. This is done by calling ```UsingProbability``` to set desired probabilities.

Here is an example of customizing probabilities for leading and trailing consonants:
```csharp
var g = new NameGenerator()
        .UsingSyllables(x => x
            .WithVowels("ae")
            .WithLeadingConsonants("str")
            .WithTrailingConsonants("mnl"))
        .UsingProbability(x => x
            .OfLeadingConsonants(1.0)     // Onsets appear 100% of the time
            .OfTrailingConsonants(0.20)); // Codas appear 20% of the time
```
Probability values must be a ```double``` between 0.0 and 1.0 inclusive. A value of 0.0 corresponds to 0% probability and 1.0 corresponds to 100% probability.

In example above, the ```NameGenerator``` will use syllables that always have a leading consonant, but only have a trailing consonant 20% of the time.

Syllabore allows you to adjust the probabilities for the following settings:
| For each syllable, the probability that... | Method to Call | Default value if characters added, but custom probability not supplied |
| ------- | -------------- | ------------- |
| ...a leading consonant exists | ```OfLeadingConsonants(double)``` | 0.95 |
| ...a leading consonant is a sequence | ```OfLeadingConsonantIsSequence(double)``` | 0.25 |
| ...the vowel exists | ```OfVowels(double)``` | 1.00 |
| ...the vowel is a sequence | ```OfVowelIsSequence(double)``` | 0.25 |
| ...a trailing consonant exists | ```OfTrailingConsonants(double)``` | 0.10 |
| ...a trailing consonant is a sequence | ```OfTrailingConsonantIsSequence(double)``` | 0.25 |

| For each *starting* syllable, the probability that... | Method to Call | Default value if characters added, but custom probability not supplied |
| ------- | -------------- | ------------- |
| ...a leading vowel exists | ```OfLeadingVowelsInStartingSyllable(double)``` | 0.0 |
| ...a leading vowel is a sequence | ```OfLeadingVowelIsSequenceInStartingSyllable(double)``` | 0.0 |
