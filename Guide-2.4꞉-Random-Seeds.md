## Random Seeds
Syllabore uses .NET's [System.Random](https://learn.microsoft.com/en-us/dotnet/api/system.random?view=net-8.0) to simulate randomness during the generation of syllables and names. Instantiation of a ```Random``` instance is done implicitly and you don't need to worry about doing this unless you want control over the random [seed](https://learn.microsoft.com/en-us/dotnet/api/system.random.-ctor?view=net-8.0#system-random-ctor(system-int32)). 


### Setting the seeds in ```SyllableGenerator```


### Setting seeds in ```NameGenerator```


### Setting seeds in ```TransformerSet```


### Setting seeds in ```SyllableSet```