# Nilads

|   | Value |
|:---:|---|
|`ø`| Empty list |
|`Ø`| Empty string |
|`¶`| String containing just a linefeed. Also replaced by a linefeed when inside a string literal. |
|`§`| String containing just a space |
|`@`| Push an input. |
|`₸`| Push 10. |
|`ℍ`| Push 100. |

# Monads

**z** is the argument.

|   | Number | String | List |
|:---:|---|---|---|
|`!`| 1 if **z** is 0, else 0. | 1 if **z** is empty, else 0. | 1 if **z** is empty, else 0. |
|`‼`| 1 if **z** is non-zero, else 0. | 1 if **z** is non-empty, else 0. | 1 if **z** is non-empty, else 0. |
|`$`| List of **z**'s digits. | List of **z**'s characters. | Stringify all contents of **z** and join with no separator. |
|`(`| Decrement: **z**-1. | First character of **z**. | First element of **z**. |
|`)`| Inrcrement: **z**+1. | Last character of **z**. | Last element of **z**. |
|`:`| Duplicate: push two copies of **z**. | Duplicate. | Duplicate. |
|`b`| Convert **z** to binary. |  | Convert **z** from binary. |
|`c`| Character at code point **z**. | Code point of first character of **z**. |
|`d`| List of the divisors of **z**. | Parse **z** as a number. | Convert from base 10. |
|`e`| 10<sup> **z**</sup> | Run contents of **z** as Gaia code. | Dump contents of **z** onto the stack. |
|`f`| Factorial of **z**. | Permutations of **z**. | Permutations of **z**. |
|`g`|  | Read contents of the file given by the file path in **z**. If **z** is empty, read the source file instead. | Grade up **z** (sort the indices of **z** by their value). |
|`h`| Convert **z** to base 16. |  | Convert **z** from base 16. |
|`i`| Identity: push **z**. | Identity. | Identity. |
|`l`| Length of **z**. | Length. | Length. |
|`n`|  |  | Depth of **z**. |
|`o`|  | 1 if **z** is in sorted order (increasing or decreasing), else 0. | 1 if **z** is in sorted order (increasing or decreasing), else 0. |
|`p`| Print **z**. | Print. | Print. |
|`q`| Print **z** plus a newline. | Printline. | Printline. |
|`r`| Parity: **z** mod 2. |  | Get all pairs of **z**'s elements. |
|`s`| **z**<sup> 2</sup> | Enumerate. | Enumerate: `[i, z[i]]` for `i` in 1..len(**z**). |
|`t`| Totient of **z**. |  | Transpose of **z**. One-dimensional lists are considered to be two-dimensional with 1 row. |
|`u`| Square root of **z**. | Remove duplicate characters from **z**. | Remove duplicate elements from **z**. |
|`v`| Reverse. | Reverse. | Reverse. |
|`w`| Wrap: push [**z**]. | Wrap. | Wrap. |
|`y`| 1 if **z** is an integer, else 0. | 1 if all characters of **z** are equal, else 0. | 1 if all elements of **z** are equal, else 0. |
|`z`| 2<sup> **z**</sup> |  | Powerset of **z**. |
|`\`| Discard **z**. | Discard **z**. | Discard **z**. |
|`_`| Negation: -**z**. |  | Flatten **z**. |
|`~`| Bitwise negate. | Swap case of letters in **z**. |  |
|`…`| If **z** is positive, range from 0 to **z**-1. If **z** is negative, the downward range from 0 to **z**+1. If **z** is 0, []. | All prefixes of **z**: each element is mapped to the elements before it, including itself. | Prefixes. |
|`┅`| If **z** is positive, range from 1 to **z**. If **z** is negative, the downward range from -1 to **z**. If **z** is 0, [0]. | All suffixes of **z**: each element is mapped to the elements after it, including itself. | Suffixes. |
|`Σ`| Digital sum. |  | Sum of **z**. |
|`Π`| Digital product. |  | Product of **z**. |
|`⌋`| Floor. | Lowercase. | Minimum of **z**. |
|`⌉`| Ceil. | Uppercase. | Maximum of **z**. |
|`ċ`| List containing **z** 0's. | List of the code points of the characters in **z**. | List of indices of **z**: `range(len(z))` |
|`ḋ`| Prime factors of **z** as [factor, exponent] pairs. | All contiguous substrings of **z**. | All contiguous sublists of **z**. |
|`ė`| cos(**z**). | Run-length encoding of **z**. | Run-length encoding of **z**. |
|`ḟ`| Subfactorial of **z**. | Derangements of **z**. | Derangements of **z**. |
|`ḣ`| **z** times 2. | Remove the last character of **z**. | Remove the last element of **z**. |
|`ṁ`| Pop the stack value at index **z** and push it (1 is the top of the stack). |  | Get all the maximal elements of **z**. |
|`ṅ`| List of the first **z** prime numbers. | Pull out the last character of **z**, leaving the rest on the stack below it. | Pull out the last element of **z**, leaving the rest on the stack below it. |
|`ȯ`| Sign of **z**: -1 if negative, 0 if 0, 1 if positive. | Sort **z**. | Sort **z**. |
|`ṗ`| 1 if **z** is prime, else 0. |  |  |
|`ṙ`| String representation of **z**. | String representation of **z**. | String representation of **z**. |
|`ṡ`| sin(**z**). | Split **z** on spaces. | Join **z** with spaces. |
|`ṫ`| tan(**z**). | Palindromize: turn **z** into a palindrome by taking all but the last character, reversing it, and appending it to the original **z**. | Palindromize: turn **z** into a palindrome by taking all but the last element, reversing it, and appending it to the original **z**. |
|`ẋ`| Reciprocal: 1/**z**. | Split **z** into runs of the same character. | Split **z** into runs of the same element. |
|`ẏ`| 1 if **z** is positive, else 0. | 1 if there are no lowercase letters in **z**, else 0. | 1 if there are no falsy elements in **z**, else 0. |
|`ḍ`| List of prime factors of **z**. | All partitions of **z**. | All partitions of **z**. |
|`ẹ`| arccos(**z**). |  | Run-length decode **z**. |
|`ḥ`| **z** divided by 2. | Remove the first character of **z**. | Remove the first element of **z**. |
|`ṃ`| Copy the stack value at index **z** and push it (1 is the top of the stack). |  | Get all the minimal elements of **z**. |
|`ṇ`| Push the **z**<sup>th</sup> prime number. | Pull out the first character of **z**, leaving the rest on the stack below it. | Pull out the first element of **z**, leaving the rest on the stack below it. |
|`ọ`| Sign: -1 if **z** is negative, 0 if **z** is 0, 1 if **z** is positive. | Trim: remove leading and trailing whitespace from **z**. | Deltas: the differences between consecutive elements of **z**. |
|`ṛ`| Random integer from 1 to **z**. | Randomly choose a character from **z** and push it. | Randomly choose an element from **z** and push it. |
|`ṣ`| arcsin(**z**). | Split **z** on newlines. | Join **z** with newlines. |
|`ṭ`| arctan(**z**). | 1 if **z** is a palindrome, else 0. | 1 if **z** is a palindrome, else 0. |
|`ụ`| 1 if **z** is a perfect square, else 0. | Extract words: split by newlines, then split each resulting string by spaces. | Join any elements of **z** that are lists with spaces, then join **z** with newlines. |
|`ỵ`| 1 if **z** is negative, else 0. | 1 if there are no uppercase letters in **z**, else 0. | 1 if there are no truthy elements in **z**, else 0. |

# Dyads

In this list, **x** and **y** are the arguments when the types are the same. When the types are different, **n** is the number, **s** is the string, **l** is the list.

|     | Num, Num | Num, Str | Num, List | Str, Str | Str, List | List, List |
|:---:|----------|----------|-----------|----------|-----------|------------|
|`%`| **x** mod **y**. | Every **n**<sup>th</sup> character of **s**. | Every **n**<sup>th</sup> element of **l**. | Split **x** around occurrences of **y**, but keep the separators in the result. | Split **l** around instances of **s**, but keep the separators in the result. | Split **x** around occurrences of **y** as a sublist, but keep the separators in the result. |
|`&`| **x** bitwise AND **y**. | Repeat each character of **s** **n** times. | Repeat each element of **l** **n** times. | Set intersection of the characters of x and y. |  | Set intersection of **x** and **y**. |
|`*`| **x**<sup> **y**</sup>. |  | Cartesian power of **l** by **n**. |  |  |  |
|`+`| **x** + **y**. | **n** concatenated to **s**. | **n** added into **l**. | **y** concatenated to **x**. | **s** added into **l**. | **y** concatenated to **x**. |
|`,`| Pair: push [**x**, **y**]. | Pair. | Pair. | Pair. | Pair. | Pair. |
|`/`| Integer division of **x** by **y**. | Split **s** into **n**-length chunks. The last one may be shorter. | Split **s** into **n**-length chunks. The last one may be shorter. | Split **x** around occurrences of **y**, and discard empty pieces. | Split **l** around instances of **s**, and discard empty pieces. | Split **x** around occurences of **y** as a sublist, and discard empty pieces. |
|`;`| Push **x**, then **y**, then **x**. | Push **x**, then **y**, then **x**. | Push **x**, then **y**, then **x**. | Push **x**, then **y**, then **x**. | Push **x**, then **y**, then **x**. | Push **x**, then **y**, then **x**. |
|`<`| 1 if **x** is less than **y**, else 0. | The first **n** character of **s**. | The first **n** elements of **l**. | 1 if **x** is lexicographically before **y**, else 0. |  | 1 if **x** is lexicographically before **y**, else 0. |
|`=`| 1 if **x** = **y**, else 0. | **n**<sup> th</sup> character of **s**. | **n**<sup> th</sup> element of **l**. | 1 if **x** = **y**, else 0. |  | 1 if **x** = **y**, else 0. |
|`>`| 1 if **x** is greater than **y**, else 0. | All but the first **n** character of **s**. | All but the first **n** elements of **l**. | 1 if **x** is lexicographically after **y**, else 0. |  | 1 if **x** is lexicographically after **y**, else 0. |
|`B`| Convert **x** to base **y**. | Convert **n** to base len(**s**), then (0-based) index each digit into **s**. | Convert **l** from base **n**. | For each character in **x**, get its (0-based) index in **y**. Convert the resulting indices from base len(**y**). |  |  |
|`C`| Compare: -1 if **x**<**y**, 0 if **x**=**y**, 1 if **x**>**y**. | Count the occurrences of **n** in **s**. | The number of times **n** appears in **l**. | The number of times **y** appears in **x** (non-overlapping). | The number of times **s** appears in **l**. | Count the occurrences of **y** as a sublist of **x**. |
|`D`| Absolute difference. | Delete character of **s** at index **n**. | Delete element of **l** at index **n**. | Multiset difference of the characters of **x** and **y**. |  | Multiset difference of **x** and **y**. |
|`E`| **x** * 10<sup> **y**</sup>. | Extract the character of **s** at index **n**. | Extract the element of **l** at index **n**. |  |  | Extract the elements of **x** and indices given by the elements of **y**. |
|`I`| Round **x** to **y** decimal places. | Index of first appearance **n** in **s**. | Index of first appearance **n** in **l**. | Index of first occurrence of **y** in **x**. | Index of **s** in **l**. | Index of first occurrence of **y** in **x** as a sublist. |
|`K`| Binomial coefficient: **x** choose **y**. |  | All subsets of **l** that are size **n**. | Keep only characters of **x** that are in **y**. |  | Keep only elements of **x** that are also in **y**. |
|`N`| If **x** > **y**, range from **x** to **y**-1. If **y** < **x**, downward range from **x** to **y**+1. If **x** = **y**, []. |  |  | Multiset intersection of the characters of **x** and **y**. |  | Multiset intersection of **x** and **y**. |
|`S`| 1 if **x** and **y** are coprime (relatively prime), else 0 | Split **s** into two sections, the first of which has length **n**. | Split **l** into two sections, the first of which has length **n**. | Split **x** around the first occurrence of **y**. | Split **l** around first occurence of **s**. | Split **x** around the first occurrence of **y** (as a sublist). |
|`U`| If **x** > **y**, range from **x** to **y**. If **y** < **x**, downward range from **x** to **y**. If **x** = **y**, [**x**]. |  |  | Multiset union of the characters of **x** and **y**. |  | Multiset union of **x** and **y**. |
|`Z`| Divmod; push **x**/**y** and **x**%**y**. | Unzip **s** by **n**. | Unzip **l** by **n**. | Interleave **x** and **y**. |  | Interleave **x** and **y**. |
|`^`| **x** bitwise XOR **y**. |  |  | Symmetric set difference of the characters of **x** and **y**. |  | Symmetric set difference of **x** and **y**. |
|`\|`| **x** bitwise OR **y**. |  |  | Set union of the characters of **x** and **y**. |  | Set union of **x** and **y**. |
|`⊂`| 1 if **x** <= **y**, else 0. | Stretch left; repeat the first character of **s** enough times to make it at least length **n**. Use spaces if **s** is empty. | Stretch left; repeat the first element of **l** enough times to make it at least length **n**. Use `0`s if **l** is empty. | 1 if **x** is a subset of **y**, else 0. |  | 1 if **x** is a subset of **y**, else 0. |
|`⊃`| 1 if **x** >= **y**, else 0. | Stretch right; repeat the last character of **s** enough times to make it at least length **n**. Use spaces if **s** is empty. | Stretch right; repeat the last element of **l** enough times to make it at least length **n**. Use `0`s if **l** is empty. | 1 if **x** is a superset of **y**, else 0. |  | 1 if **x** is a superset of **y**, else 0. |
|`∧`| Logical AND. | Logical AND. | Logical AND. | Logical AND. | Logical AND. | Logical AND. |
|`∨`| Logical OR. | Logical OR. | Logical OR. | Logical OR. | Logical OR. | Logical OR. |
|`×`| **x** times **y**. | Repeat **s** **n** times. | Repeat **l** **n** times. | Cartesian product of **x** and **y**. | Join **l** by **s**. | Cartesian product of **x** and **y**. |
|`÷`| **x** divided by **y**. | Split **s** into **n** roughly equal-length chunks. | Split **l** into **n** roughly equal-length chunks. | Split **x** around occurrences of **y**. | Split **l** around instances of **s**. | Split **x** around occurrences of **y** (as a sublist). |
|`⁻`| **x** minus **y**. |  | Remove all instances of **n** from **l**. | Remove all characters in **y** from **x**. | Remove all instances of **s** from **l**. | For each element of **y**, remove all instances of it from **x**. |
|`¤`| Swap: Push **y**, then **x**. | Swap | Swap | Swap | Swap | Swap |
|`Ė`| 1 if **y** divides **x**, else 0. | 1 if **n** is in **s**, else 0. | 1 if **l** contains **n**, else 0 | 1 if **y** appears in **x**, else 0. | 1 if **l** contains **s**, else 0 | 1 if **x** contains **y** (as an element), else 0 |
|`Ṁ`| Maximum of **x** and **y**. |  | Treating **l** as a 2D array, rotate it clockwise **n** times. | Maximum of **x** and **y**. |  | Maximum of **x** and **y**. |
|`Ṃ`| Minimum of **x** and **y**. |  | Treating **l** as a 2D array, rotate it counterclockwise **n** times. | Minimum of **x** and **y**. |  | Minimum of **x** and **y**. |

# Extended Nilads

|   | Value |
|:---:|---|
|`€.`| Debug info: print the contents of the stack. |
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
|`₵X`| Uppercase consonants excluding **y**: `'BCDFGHJKLMNPQRSTVWXZ'`. |
|`₵Y`| Uppercase vowels including **y**: `'AEIOUY'`. |
|`₵a`| Lowercase alphabet: `'abcdefghijklmnopqrstuvwxyz'`. |
|`₵c`| Lowercase consonants: `'bcdfghjklmnpqrstvwxyz'`. |
|`₵h`| Lowercase hex digits: `'0123456789abcdef'`. |
|`₵q`| Lowercase QWERTY: `['qwertyuiop', 'asdfghjkl', 'zxcvbnm']`. |
|`₵r`| The Gaia codepage. |
|`₵v`| Lowercase vowels: `'aeiou'`. |
|`₵x`| Lowercase consonants excluding **y**: `'bcdfghjklmnpqrstvwxz'`. |
|`₵y`| Lowercase vowels including **y**: `'aeiouy'`. |

# Extended Monads

|   | Number | String | List |
|:---:|---|---|---|
|`€[`|  |  | Left align the elements of **z** (and pad with spaces) |
|`€\|`|  |  | Centre align the elements of **z** (and pad with spaces) |
|`€]`|  |  | Right align the elements of **z** (and pad with spaces) |

# Extended Dyads

None to speak of...

# Date/time Nilads

|   | Value |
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