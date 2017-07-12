# Nilads

|   | Effect |
|:---:|---|
|`ø`| Empty list |
|`Ø`| Empty string |
|`¶`| String containing just a linefeed |
|`§`| String containing just a space |
|`₵C`| All consonants, including y`'bcdfghjklmnpqrstvwxyz'`|
|`₵D`| Digits: `'0123456789'` |
|`₵E`| Euler's number |
|`₵L`| Lowercase alphabet: `'abcdefghijklmnopqrstuvwxyz'` |
|`₵P`| Pi |
|`₵Q`| QWERTY: `['qwertyuiop', 'asdfghjkl', 'zxcvbnm']` |
|`₵U`| Uppercase alphabet: `'ABCDEFGHIJKLMNOPQRSTUVWXYZ'` |
|`₵V`| Vowels, excluding y: `'aeiou'` |
|`₵X`| Consonants, excluding y: `'bcdfghjklmnpqrstvwxz'` |
|`₵Y`| Vowels, including y: `'aeiouy'` |

# Monads

*z* is the argument.

|   | Type | Effect |
|:---:|:---:|---|
|`!`| num | 1 if *z* is 0, else 0. |
|`!`| str | 1 if *z* is empty, else 0. |
|`!`| list| 1 if *z* is empty, else 0. |
|`$`| num | List of *z*'s digits. |
|`$`| str | List of *z*'s characters. |
|`$`| list| Stringify all contents of *z* and join with no separator. |

# Dyads