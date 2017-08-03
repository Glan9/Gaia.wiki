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

|   | Effect |
|:---:|---|
|`∂a`| 0 if a.m., 1 if p.m. |
|`∂A`| AM or PM, as string |
|`∂d`| Day of the month, 1-31 |
|`∂D`| Day of the month, 1-31, as string with leading 0 |
|`∂h`| Hour, 0-23 |
|`∂H`| Hour, 0-23, as a string with leading 0 |
|`∂i`| Hour, 1-12 |
|`∂I`| Hour, 1-12, as a string with leading 0 |
|`∂k`| List containing the days in each month: `[31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]` |
|`∂K`| List containing the days in each month in a leap year: `[31, 29, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31]` |
|`∂l`| 1 if the current year is a leap year, else 0 |
|`∂L`| The next leap year after the current year |
|`∂m`| Month, 1-12 |
|`∂M`| Month, 1-12, as string with leading 0 |
|`∂n`| Minute, 0-59 |
|`∂N`| Minute, 0-59, as string with leading 0 |
|`∂o`| List containing short names of the months: `["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]` |
|`∂O`| List containing full names of the months: `["January", "February", "March", "April", "May", "June", "July", "August", "September", "October", "November", "December"]` |
|`∂q`| List containing short forms of the names of the days of the week: `["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"]` |
|`∂Q`| List containing the full names of the days of the week: `["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"]` |
|`∂s`| Second, 0-59 |
|`∂S`| Second, 0-59, as string with leading 0 |
|`∂t`| Time, as a list of [hour (0-23), minute (0-59), second (0-59)] |
|`∂T`| Time, as a list of [hour (1-12), am/pm, minute (0-59), second (0-59)] |
|`∂u`| Milliseconds, 0-999 |
|`∂U`| Microseconds, 0-999,999 |
|`∂w`| Day of the week, 1-7 = Sunday to Saturday |
|`∂W`| Day of the week, 1-7 = Monday to Sunday |
|`∂x`| Date, as a list of [year, month, day] |
|`∂X`| Datetime, as a list of [year, month, day, day of the week, hour, minute, second, milliseconds] (assume each is the lowercase version of its respective nilad) |
|`∂y`| Year, as a straight number |
|`∂Y`| Last 2 digits of the year, as number |
|`∂Z`| Time stamp: number of milliseconds passed since 00:00:00 January 1st, 1970 |
|`∂z`| Time zone, as hours difference from GMT/UTC |