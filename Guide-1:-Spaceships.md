# Overview
This is a guide for creating a generator suitable for spaceships in the format `<military-like prefix>`-`<space-sounding-name>`. The resulting generator outputs names like:
```
NNX Tanorus
LMU Lirades
AVS Sonovium
```
## Table of Contents
* [Part 1: Initializing a composite generator](#part-1)
* [Part 2: Shaping the prefix](#part-2)
* [Part 3: Improving prefix output](#part-3)
* [Part 4: Shaping ship names](#part-4)
* [Part 5: Adding specific suffixes](#part-1)


# Part 1
The style of name we're looking for will require two generators: one for the acronym part then a separate one for the actual name. We can begin by constructing a composite generator that uses two `NameGenerators` internally.

```C#
    public class SpaceshipGenerator
    {
        private NameGenerator _prefixGenerator;
        private NameGenerator _shipGenerator;

        public SpaceshipGenerator()
        {
            _prefixGenerator = new NameGenerator();
            _shipGenerator = new NameGenerator();
        }

        public string Next()
        {
            var prefix = _prefixGenerator.Next().ToUpper();
            var ship = _shipGenerator.Next();

            return String.Format("{0} {1}", prefix, ship);
        }
    }
```
This barebones generator will output names like the following:
```
RUMOU Zaivi
CHAUWA Troflau
PLUCHI Hoivea
```
This is because a default `NameGenerator` uses [all consonants and vowels in the English language](https://github.com/kesac/Syllabore/wiki/Defaults).
We'll want to begin shaping the output in the next few steps!

# Part 2
For the prefix, we're only interested in 3-letter combinations. We don't really need all letters in the alphabet so we'll choose a subset that look cool when put side by side. For simplicity, we'll change the provider probabilities so that only consonants are used. This lets us define all our letters as consonants out of simplicity.
```C#
        public SpaceshipGenerator()
        {
            _prefixGenerator = new NameGenerator()
                .UsingProvider(x => x
                    .WithConsonants("UVXSHMLAMN")
                    .WithProbability(x => x
                        .VowelExists(0.0)
                        .LeadingConsonantExists(1.0)
                        .TrailingConsonantExists(0.0)));

            _shipGenerator = new NameGenerator();
        }
```
Making the changes above changes our output to look like the following:
```
SS Yuspai
ML Wiaclu
NS Raki
```
Which is sort of ok, but the prefix can still be made better.

# Part 3
Let's improve the prefix by doing the following things:
1. Make cooler letters get used more often
2. Set the prefix length to 3 letters
3. Improve output, by filtering prefixes composed of only one letter (ie. "AAA")
```C#
        public SpaceshipGeneratorV3()
        { 
            _prefixGenerator = new NameGenerator()
                .UsingProvider(x => x
                    .WithConsonants("SHMLAMN").Weight(1)
                    .WithConsonants("UVX").Weight(2) // These letters will appear twice more likely than others
                    .WithProbability(x => x
                        .VowelExists(0.0)
                        .LeadingConsonantExists(1.0)
                        .TrailingConsonantExists(0.0)))
                .UsingFilter(x => x
                    .DoNotAllowPattern(@"(\w)\1\1")) // Regex for three consecutive same letters
                .UsingSyllableCount(3); // In our case, this changes prefix length, not syllable count

            _shipGenerator = new NameGenerator();
        }
```
This now outputs prefixes like:
```
VLU Pleatrae
ASX Glipe
AMV Ouria
```