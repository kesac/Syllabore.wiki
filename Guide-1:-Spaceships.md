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

        public SpaceshipGeneratorV1()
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

