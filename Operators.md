Throughout this list, `N/I` means "not implemented". Blanks cells mean the operator is (currently) undefined for that type or combination of types.

This page is a work in progress.

# Nilads

|   | Effect |
|:---:|---|
|`ø`| Empty list |
|`Ø`| Empty string |
|`¶`| String containing just a linefeed |
|`§`| String containing just a space |
|`₵C`| All consonants, including y: `'bcdfghjklmnpqrstvwxyz'`|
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

|   | Number | String | List |
|:---:|---|---|---|
|`!`| 1 if *z* is 0, else 0. | 1 if *z* is empty, else 0. | 1 if *z* is empty, else 0. |
|`$`| List of *z*'s digits. | List of *z*'s characters. | Stringify all contents of *z* and join with no separator. |
|`(`| Decrement: *z*-1. | First character of *z*. | First element of *z*. |
|`)`| Inrcrement: *z*+1. | Last character of *z*. | Last element of *z*. |
|`:`| Duplicate: push two copies of *z*. | Duplicate. | Duplicate. |
|`e`| 10<sup> *z*</sup> | Run contents of *z* as Gaia code. **N/I** | Dump contents of *z* onto the stack. |
|`i`| Identity: push *z*. | Identity. | Identity. |
|`l`| Length | Length | Length |
|`t`| Totient of *z*. **N/I** |  | Transpose of *z*. One-dimensional lists are considered two be two-dimensional with 1 row. |
|`v`| Reverse. | Reverse. | Reverse. |
|`w`| Wrap: push [*z*]. | Wrap. | Wrap. |
|`\`| Discard *z*. | Discard *z*. | Discard *z*. |
|`_`| Negation: -*z*. |  | Flatten *z*. |
|`…`| If *z* is positive, range from 0 to *z*-1. If *z* is negative, the downward range from 0 to *z*+1. If *z* is 0, []. | Word range to *z*: if *z* is purely alphabetic, the list of all "words" that come before it alphabetically. | All prefixes of *z*: each element is mapped to the elements before it, including itself. |
|`┅`| If *z* is positive, range from 1 to *z*. If *z* is negative, the downward range from -1 to *z*. If *z* is 0, [0]. | Character range from NUL to the first character in *z*. | All suffixes of *z*: each element is mapped to the elements after it, including itself. |
|`Σ`| Digital sum. |  |  |
|`⌋`| Floor. | Lowercase. | Push the first element of *z*, while leaving *z* on the stack below it. |
|`⌉`| Ceil. | Uppercase. | Push the lasst element of *z*, while leaving *z* on the stack below it. |
|`ọ`| Sign: -1 if *z* is negative, 0 if *z* is 0, 1 if *z* is positive. | Trim: remove leading and trailing whitespace from *z*. | Deltas: the differences between consecutive elements of *z*. |
|`ḣ`| *z* times 2. | The last character of *z*. | The last element of *z*. |
|`ḥ`| *z* divided by 2. | The first character of *z*. | The first element of *z*. |
|`ṡ`| sin(*z*). | Split *z* on spaces. | Join *z* with spaces. |
|`ṣ`| arcsin(*z*). | Split *z* on newlines. | Join *z* with newlines. |
|`ṫ`| tan(*z*). | Palindromize: turn *z* into a palindrome by taking all but the last character, reversing it, and appending it to the original *z*. | Palindromize: turn *z* into a palindrome by taking all but the last element, reversing it, and appending it to the original *z*. |
|`ż`| 2<sup> *z*</sup>. |  | Powerset of *z*. **N/I** |
|``|  |  |  |

# Dyads