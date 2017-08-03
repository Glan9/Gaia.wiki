Throughout this list, `N/I` means "not implemented". Blanks cells mean the operator is (currently) undefined for that type or combination of types.

This page is a work in progress.

# Nilads

|   | Effect |
|:---:|---|
|`ø`| Empty list |
|`Ø`| Empty string |
|`¶`| String containing just a linefeed. Also replaced by a linefeed when inside a string literal. |
|`§`| String containing just a space |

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
|`t`| Totient of *z*. **N/I** |  | Transpose of *z*. One-dimensional lists are considered to be two-dimensional with 1 row. |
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


# Extended Nilads

|   | Effect |
|:---:|---|
|`₵A`| Uppercase alphabet: `'ABCDEFGHIJKLMNOPQRSTUVWXYZ'`. |
|`₵C`| Uppercase consonants: `'BCDFGHJKLMNPQRSTVWXYZ'`. |
|`₵D`| Digits: `0123456789`. |
|`₵E`| Euler's number. |
|`₵H`| Uppercase hex digits: `'0123456789ABCDEF'`. |
|`₵P`| Pi. |
|`₵Q`| Uppercase QWERTY: `['QWERTYUIOP', 'ASDFGHJKL', 'ZXCVBNM']`. |
|`₵R`| All printable ASCII characters. |
|`₵V`| Uppercase vowels: `'AEIOU'`. |
|`₵W`| Word characters: `'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_'`. |
|`₵X`| Uppercase consonants excluding y: `'BCDFGHJKLMNPQRSTVWXZ'`. |
|`₵Y`| Uppercase vowels including y: `'AEIOUY'`. |
|`₵a`| Lowercase alphabet: `'abcdefghijklmnopqrstuvwxyz'`. |
|`₵c`| Lowercase consonants: `'bcdfghjklmnpqrstvwxyz'`. |
|`₵h`| Lowercase hex digits: `'0123456789abcdef'`. |
|`₵q`| Lowercase QWERTY: `['qwertyuiop', 'asdfghjkl', 'zxcvbnm']`. |
|`₵r`| The Gaia codepage. |
|`₵v`| Lowercase vowels: `'aeiou'`. |
|`₵x`| Lowercase consonants excluding y: `'bcdfghjklmnpqrstvwxz'`. |
|`₵y`| Lowercase vowels including y: `'aeiouy'`. |

# Extended Monads


# Extended Dyads

None to speak of...

# Date/time nilads
