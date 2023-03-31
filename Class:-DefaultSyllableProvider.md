
### DefaultSyllableProvider
For convenience, an instance of `NameGenerator` can be used without any additional setup or customization. It will use `DefaultSyllableProvider` as the provider. The default vowel-consonant pool and probabilities it uses are as follows:
* `Leading Consonants`
  * "B", "C", "D", "F", "G", "H", "J", "K", "L", "M", "N", "P", "Q", "R", "S", "T", "V", "W", "X", "Y", "Z"
* `Leading Consonant Sequences`
  * "CH", "SH", "BL", "CL", "FL", "PL", "GL", "BR", "CR", "DR", "PR", "TR", "TH", "SC", "SP", "ST", "SL", "SPR"
* `Vowels`
  * "A", "E", "I", "O", "U"
* `Vowel Sequences`
  * "AE", "EA", "AI", "IA", "AU", "AY", "IE", "OI", "OU", "EY"
* `Trailing Consonants`
  * "B", "C", "D", "F", "G", "H", "K", "L", "M", "N", "P", "R", "S", "T", "V", "X", "Y"
* `Trailing Consonant Sequences`
  * "CK", "ST", "SC", "NG", "NK", "RSH", "LSH", "RK", "RST", "NCT", "XT"
* Probabilities
  * Leading Consonant Exists = 0.95
  * Leading Consonant Becomes Sequences = 0.25
  * Vowel Exists = 1.0
  * Vowel Becomes Sequence = 0.25
  * Trailing Consonant Exists = 0.10
  * Trailing Consonant Becomes Sequence = 0.25