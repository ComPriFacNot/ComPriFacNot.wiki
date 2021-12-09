# ComPriFacNot (Compact Prime Factor Notation): Basics #

Language: :uk: **English**; [:de: Deutsch](basics_de)

Author(s): See [Git history](basics_en/_history)  
Version: 3.4, 2021-12-09  
Since: 1.0, 2021-11-29

<!--
@author see git history
-->

<!-- Line length limit/print margin: 100 (exceptions: lines with tables)                         -->

<!-- IDs for links; eases the maintenance of this page in different languages -->
<!-- Internal links, sort by structure number -->
[#TOC]: #0--table-of-contents
[#INTRO]: #1--introduction
[#INTRO_EXAMPLES]: #11--examples
[#INTRO_EXAMPLES_JAVA]: #111--java
[#INTRO_EXAMPLES_JAVASCRIPT]: #112--javascript
[#INTRO_EXAMPLES_VISUAL_BASIC]: #113--visualbasic
[#DIGITS]: #2--digits
[#FIRST_PRIME_NUMBERS]: #21--first-prime-numbers
[#BASIC_DIGITS]: #22--basic-digits
[#ALIAS_DIGITS]: #23--alias-digits
[#BASES]: #3--bases
[#BASIC_BASES]: #31--basic-bases
[#EXTENDED_BASES]: #32--extended-bases
[#EXPONENTS]: #4--exponents
[#DEFAULT_NOTATION]: #41--standard-notation
[#ALTERNATE_NOTATION]: #42--alternate-notation
[#ALTERNATE_NOTATION_EXAMPLE]: #421--example
[#COMPONENTS]: #5--components
[#BASIC_COMPONENTS]: #51--basic-components
[#EXTENDED_COMPONENTS]: #52--extended-components
[#NUMBERS]: #6--numbers
[#NATURAL_NUMBERS]: #61--natural-numbers
[#SIGN]: #62--sign
[#INTEGERS]: #63--integers
[#RATIONAL_NUMBERS]: #64--rational-numbers
[#SHAM_FRACTIONS]: #641--sham-fractions
[#PROPER_FRACTIONS]: #642--proper-fractions
[#MIXED_NUMBERS]: #643--mixed-numbers
[#MIXED_NUMBERS_MATHS_NOTATION]: #644--mathematical-notation
[#POSITIVE_FRACTIONS]: #645--positive-fractions
[#NEGATIVE_FRACTIONS]: #646--negative-fractions
[#NUMBER_NOTATIONS]: #65--notations
[#BASIC_NUMBERS]: #651--basic-numbers
[#EXTENDED_NUMBERS]: #652--extended-numbers
[#NUMBERS_EXAMPLES]: #653--examples
[#NUMBERS_EXAMPLES_INTEGERS]: #6531--natural-numbers-including-0
[#NUMBERS_EXAMPLES_FRACTIONS]: #6532--rational-numbers-without-natural-numbers
[#NUMBERS_EXAMPLES_PI]: #6533--mathematical-constant-π
[#NAVIGATION]: #7---navigation
<!-- External links, ordered by ID -->
[BASE62]: https://en.wikipedia.org/wiki/Base62
[BASE64]: https://en.wikipedia.org/wiki/Base64
[COMMUTATIVE_PROPERTY]: https://en.wikipedia.org/wiki/Commutative_property
[DECIMAL_DIGITS]: https://en.wikipedia.org/wiki/Arabic_numerals
[EBCDIC_500]: https://de.wikipedia.org/wiki/Extended_Binary_Coded_Decimal_Interchange_Code#EBCDIC_500
[EBCDIC_DF.03-DRV]: https://de.wikipedia.org/wiki/Extended_Binary_Coded_Decimal_Interchange_Code#EBCDIC-Variante_EBCDIC.DF.03-DRV_(CCSN:EDF03DRV)
[E_MATHEMATICAL_CONSTANT]: https://en.wikipedia.org/wiki/E_(mathematical_constant)
[HEXADECIMAL_DIGITS]: https://en.wikipedia.org/wiki/Hexadecimal
[INTEGER]: https://en.wikipedia.org/wiki/Integer
[LATIN_DIGITS]: https://en.wikipedia.org/wiki/Latin_numerals
[NATURAL_NUMBERS]: https://en.wikipedia.org/wiki/Natural_number
[PLAIN_TEXT]: https://en.wikipedia.org/wiki/Plain_text
[PRECEDENCE]: https://en.wikipedia.org/wiki/Order_of_operations
[RATIONAL_NUMBERS]: https://en.wikipedia.org/wiki/Rational_number
[SI_PREFIXES]: https://en.wikipedia.org/wiki/Metric_prefix
[SIGN_VALUE_NOTATION]: https://en.wikipedia.org/wiki/Sign-value_notation
[UNICODE]: https://unicode.org/

## 0  Table of Contents ##

<!-- Following Table of Contents is automatic generated and updated via Visual Studio Code, do not
     edit!!! -->

- [ComPriFacNot (Compact Prime Factor Notation): Basics](#comprifacnot-compact-prime-factor-notation-basics)
  - [0  Table of Contents](#0--table-of-contents)
  - [1  Introduction](#1--introduction)
    - [1.1  Examples](#11--examples)
      - [1.1.1  Java](#111--java)
      - [1.1.2  JavaScript](#112--javascript)
      - [1.1.3  VisualBasic](#113--visualbasic)
  - [2  Digits](#2--digits)
    - [2.1  First prime numbers](#21--first-prime-numbers)
    - [2.2  Basic digits](#22--basic-digits)
    - [2.3  Alias digits](#23--alias-digits)
    - [2.4  Unused chars](#24--unused-chars)
  - [3  Bases](#3--bases)
    - [3.1  Basic bases](#31--basic-bases)
    - [3.2  Extended bases](#32--extended-bases)
  - [4  Exponents](#4--exponents)
    - [4.1  Standard notation](#41--standard-notation)
    - [4.2  Alternate notation](#42--alternate-notation)
      - [4.2.1  Example](#421--example)
  - [5  Components](#5--components)
    - [5.1  Basic components](#51--basic-components)
    - [5.2  Extended components](#52--extended-components)
  - [6  Numbers](#6--numbers)
    - [6.1  Natural numbers](#61--natural-numbers)
    - [6.2  Sign](#62--sign)
    - [6.3  Integers](#63--integers)
    - [6.4  Rational numbers](#64--rational-numbers)
      - [6.4.1  Sham fractions](#641--sham-fractions)
      - [6.4.2  Proper fractions](#642--proper-fractions)
      - [6.4.3  Mixed numbers](#643--mixed-numbers)
      - [6.4.4  Mathematical notation](#644--mathematical-notation)
      - [6.4.5  Positive fractions](#645--positive-fractions)
      - [6.4.6  Negative fractions](#646--negative-fractions)
    - [6.5  Notations](#65--notations)
      - [6.5.1  Basic numbers](#651--basic-numbers)
      - [6.5.2  Extended numbers](#652--extended-numbers)
      - [6.5.3  Examples](#653--examples)
        - [6.5.3.1  Natural numbers including 0](#6531--natural-numbers-including-0)
        - [6.5.3.2  Rational numbers without natural numbers](#6532--rational-numbers-without-natural-numbers)
        - [6.5.3.3  Mathematical constant π](#6533--mathematical-constant-π)
  - [7  ⎈ Navigation](#7---navigation)

## 1  Introduction ##

ComPriFacNot (Compact Prime Factor Notation) is an approach to notate the prime factors of a
[rational number][#RATIONAL_NUMBERS] in a most compact way.

The notation of a [rationalen numbers][#RATIONAL_NUMBERS] in prime factors is "mathematical sugar"
on the one hand, but complicates the reading of the number, the spelling and the communiction of the
number to different systems on the other hand.

So there was developed an approach that notates the prime factors in a good readable but also good
system exchangeable way.

The ComPriFacNot numbers consists of [components][#COMPONENTS], that consists on their part of
[bases][#BASES], that consists on their part again of [digits][#DIGITS] and if so
[exponents][#EXPONENTS].

All elements use explicitly unformatted Unicode characters ([plain text][PLAIN_TEXT]), so that

- the notation is possible without HTML markups and
- in a computer program setting a value to a data field is possible in one sole line of code only.

### 1.1  Examples ###

#### 1.1.1  Java ####

```java
String unparsedComPriFacNot = "-((#271)²DB7³5⁴²3²²2³³+2³/3²)"; /*
   = -(271 ^ 2 * 13 * 11 * 7 ^ 3 * 5 ^ 42 * 3 ^ 22 * 2 ^ 33 + 2 ^ 3 / 3 ^ 2) */
```

#### 1.1.2  JavaScript ####

```javascript
const unparsedComPriFacNot = "-((#271)²DB7³5⁴²3²²2³³+2³/3²)"; /*
   = -(271 ^ 2 * 13 * 11 * 7 ^ 3 * 5 ^ 42 * 3 ^ 22 * 2 ^ 33 + 2 ^ 3 / 3 ^ 2) */
```

#### 1.1.3  VisualBasic ####

```vb
dim unparsedComPriFacNot as String
unparsedComPriFacNot = "-((#271)²DB7³5⁴²3²²2³³+2³/3²)"
'= -(271 ^ 2 * 13 * 11 * 7 ^ 3 * 5 ^ 42 * 3 ^ 22 * 2 ^ 33 + 2 ^ 3 / 3 ^ 2)
```

## 2  Digits ##

There are two kinds of digits:

- [Basic digits][#BASIC_DIGITS] and
- [Alias digits][#ALIAS_DIGITS]

The letters based ComPriFacNot digits are case sensitive, and in some cases even diacritical letters
are used (eg. "Ā"), so it was possible to build a large union of different sources of inspiration.

The digits are inspired from different systems in following order:

1. [Decimal digits][DECIMAL_DIGITS]
2. [Hexadecimal digits][HEXADECIMAL_DIGITS]
3. [SI prefixes][SI_PREFIXES]:
   1. Binary (KiBi, MeBi, GiBi, TeBi, PeBi, ExBi, ZeBi und YoBi) with capital (upper case) letters
   2. Decimal (Kilo, Mega, Giga, Tera, Peta, Exa, Zetta und Yotta) with small (lower case) letters
4. [Base64][BASE64]
5. [Base62][BASE62]
6. [Latin digits][LATIN_DIGITS]
7. [Unicode][UNICODE] (sometimes as decimal, sometimes as hexadecimal number)
8. [EBCDIC 500][EBCDIC_500] (sometimes as hexadecimal, sometimes as octal number)
9. [EBCDIC variant EBCDIC.DF.03-DRV (CCSN:EDF03DRV)][EBCDIC_DF.03-DRV]

### 2.1  First prime numbers ###

The first 200 prime numbers following in the decimal system (unformatted).

> __ALL STATEMENTS WITHOUT GUARANTEE!!!__

```diff
        #…0   #…1   #…2   #…3   #…4   #…5   #…6   #…7   #…8   #…9
:----:------:-----:-----:-----:-----:-----:-----:-----:-----:-----:
#00… |          2,    3,    5,    7,   11,   13,   17,   19,   23,
#01… |   29,   31,   37,   41,   43,   47,   53,   59,   61,   67,
#02… |   71,   73,   79,   83,   89,   97,  101,  103,  107,  109,
#03… |  113,  127,  131,  137,  139,  149,  151,  157,  163,  167,
#04… |  173,  179,  181,  191,  193,  197,  199,  211,  223,  227,
#05… |  229,  233,  239,  241,  251,  257,  263,  269,  271,  277,
#06… |  281,  283,  293,  307,  311,  313,  317,  331,  337,  347,
#07… |  349,  353,  359,  367,  373,  379,  383,  389,  397,  401,
#08… |  409,  419,  421,  431,  433,  439,  443,  449,  457,  461,
#09… |  463,  467,  479,  487,  491,  499,  503,  509,  521,  523,
#10… |  541,  547,  557,  563,  569,  571,  577,  587,  593,  599,
#11… |  601,  607,  613,  617,  619,  631,  641,  643,  647,  653,
#12… |  659,  661,  673,  677,  683,  691,  701,  709,  719,  727,
#13… |  733,  739,  743,  751,  757,  761,  769,  773,  787,  797,
#14… |  809,  811,  821,  823,  827,  829,  839,  853,  857,  859,
#15… |  863,  877,  881,  883,  887,  907,  911,  919,  929,  937,
#16… |  941,  947,  953,  967,  971,  977,  983,  991,  997, 1009,
#17… | 1013, 1019, 1021, 1031, 1033, 1039, 1049, 1051, 1061, 1063,
#18… | 1069, 1087, 1091, 1093, 1097, 1103, 1109, 1117, 1123, 1129,
#19… | 1151, 1153, 1163, 1171, 1181, 1187, 1193, 1201, 1213, 1217,
#20… | 1223
```

### 2.2  Basic digits ###

Basic digits are 0 und 1 and explicitly the [first 100 prime numbers][#FIRST_PRIME_NUMBERS]
from 2 inclusive to 541 (decimal) inclusive.

Following basic digits are used:

| Prime number index (decimal) | ComPriFacNot basic digits | Unicode#          | Value as decimal number | Value as hexadecimal number | Value as octal number | Origin/​inspiration source                                                 |
|-----------------------------:|:-------------------------:|-------------------|------------------------:|----------------------------:|----------------------:|---------------------------------------------------------------------------|
|                          ./. | `0` (0)                   | U+0030 (48)       | **0**                   | 0                           | 0                     | [Decimal digit][DECIMAL_DIGITS] 0                                         |
|                          ./. | `1` (1)                   | U+0031 (49)       | **1**                   | 1                           | 1                     | [Decimal digit][DECIMAL_DIGITS] 1                                         |
|                            1 | `2` (2)                   | U+0032 (50)       | **2**                   | 2                           | 2                     | [Decimal digit][DECIMAL_DIGITS] 2                                         |
|                            2 | `3` (3)                   | U+0033 (51)       | **3**                   | 3                           | 3                     | [Decimal digit][DECIMAL_DIGITS] 3                                         |
|                            3 | `5` (5)                   | U+0035 (53)       | **5**                   | 5                           | 5                     | [Decimal digit][DECIMAL_DIGITS] 5                                         |
|                            4 | `7` (7)                   | U+0037 (54)       | **7**                   | 7                           | 7                     | [Decimal digit][DECIMAL_DIGITS] 7                                         |
|                            5 | `B` (B)                   | U+0042 (66)       | 11                      | **B**                       | 13                    | [Hexadecimal digit][HEXADECIMAL_DIGITS] B                                 |
|                            6 | `D` (D)                   | U+0044 (68)       | 13                      | **D**                       | 15                    | [Hexadecimal digit][HEXADECIMAL_DIGITS] D                                 |
|                            7 | `H` (H)                   | U+0048 (72)       | **17**                  | 11                          | 21                    | [Base62 digit][BASE62] H for code **17** (decimal)                        |
|                            8 | `J` (J)                   | U+004A (74)       | **19**                  | 13                          | 23                    | [Base62 digit][BASE62] J for code **19** (decimal)                        |
|                            9 | `N` (N)                   | U+004E (78)       | **23**                  | 17                          | 27                    | [Base62 digit][BASE62] N for code **23** (decimal)                        |
|                           10 | `d` (d)                   | U+0064 (100)      | **29**                  | 1D                          | 35                    | [Base64 digit][BASE64] d for code **29** (decimal)                        |
|                           11 | `V` (V)                   | U+0076 (118)      | **31**                  | 1F                          | 37                    | [Base62 digit][BASE62] V for code **31** (decimal)                        |
|                           12 | `b` (b)                   | U+0062 (98)       | **37**                  | 25                          | 45                    | [Base62 digit][BASE62] b for code **37** (decimal)                        |
|                           13 | `f` (f)                   | U+0066 (102)      | **41**                  | 29                          | 51                    | [Base62 digit][BASE62] f for code **41** (decimal)                        |
|                           14 | `r` (r)                   | U+0072 (114)      | **43**                  | 2B                          | 53                    | [Base64 digit][BASE64] r for code **43** (decimal)                        |
|                           15 | `l` (l)                   | U+006C (108)      | **47**                  | 2F                          | 57                    | [Base62 digit][BASE62] l for code **47** (decimal)                        |
|                           16 | `S` (S)                   | U+00**53** (83)   | **53**                  | 35                          | 65                    | [Unicode][UNICODE] char S for code **53** (hexadecimal)                   |
|                           17 | `ß` (ß)                   | U+00DF (223)      | **59**                  | 3B                          | 73                    | [EBCDIC 500][EBCDIC_500] char ß for code **59** (hexadecimal)             |
|                           18 | `a` (a)                   | U+00**61** (97)   | **61**                  | 3D                          | 75                    | [Unicode][UNICODE] char a for code **61** (hexadecimal)                   |
|                           19 | `ä` (ä)                   | U+00E4 (228)      | 67                      | **43**                      | 103                   | [EBCDIC 500][EBCDIC_500] char ä for code **43** (hexadecimal)             |
|                           20 | `q` (q)                   | U+00**71** (113)  | **71**                  | 47                          | 107                   | [Unicode][UNICODE] char q for code **71** (hexadecimal)                   |
|                           21 | `s` (s)                   | U+00**73** (115)  | **73**                  | 49                          | 111                   | [Unicode][UNICODE] char s for code **73** (hexadecimal)                   |
|                           22 | `ö` (ö)                   | U+00F6 (246)      | 79                      | **4F**                      | 117                   | [EBCDIC.DF.03-DRV][EBCDIC_DF.03-DRV] char ö for code **4F** (hexadecimal) |
|                           23 | `ë` (ë)                   | U+00EB (235)      | 83                      | **53**                      | 123                   | [EBCDIC 500][EBCDIC_500] char ë for code **53** (hexadecimal)             |
|                           24 | `i` (i)                   | U+0069 (105)      | **89**                  | 59                          | 131                   | [EBCDIC 500][EBCDIC_500] char i for code **89** (hexadecimal)             |
|                           25 | `ý` (ý)                   | U+00FD (253)      | 97                      | 61                          | **141**               | [EBCDIC 500][EBCDIC_500] char ý for code **141** (decimal)                |
|                           26 | `ā` (ā)                   | U+0**101** (257)  | **101**                 | 65                          | 145                   | [Unicode][UNICODE] char ā for code **101** (hexadecimal)                  |
|                           27 | `ă` (ă)                   | U+0**103** (259)  | **103**                 | 67                          | 147                   | [Unicode][UNICODE] char ă for code **103** (hexadecimal)                  |
|                           28 | `ć` (ć)                   | U+0**107** (263)  | **107**                 | 6B                          | 153                   | [Unicode][UNICODE] char ć for code **107** (hexadecimal)                  |
|                           29 | `ĉ` (ĉ)                   | U+0**109** (265)  | **109**                 | 6D                          | 155                   | [Unicode][UNICODE] char ĉ for code **109** (hexadezimal)                  |
|                           30 | `ē` (ē)                   | U+0**113** (275)  | **113**                 | 71                          | 161                   | [Unicode][UNICODE] char ē for code **113** (hexadecimal)                  |
|                           31 | `ħ` (ħ)                   | U+0**127** (295)  | **127**                 | 7F                          | 177                   | [Unicode][UNICODE] char ħ for code **127** (hexadecimal)                  |
|                           32 | `c` (c)                   | U+0063 (99)       | 131                     | **83**                      | 203                   | [EBCDIC 500][EBCDIC_500] char c for code **83** (hexadecimal)             |
|                           33 | `ķ` (ķ)                   | U+0**137** (311)  | **137**                 | 89                          | 211                   | [Unicode][UNICODE] char ķ for code **137** (hexadecimal)                  |
|                           34 | `Ĺ` (Ĺ)                   | U+0**139** (313)  | **139**                 | 8B                          | 213                   | [Unicode][UNICODE] char Ĺ for code **139** (hexadecimal)                  |
|                           35 | `n` (n)                   | U+006E (110)      | 149                     | **95**                      | 225                   | [EBCDIC 500][EBCDIC_500] char n for code **95** (hexadecimal)             |
|                           36 | `ő` (ő)                   | U+0**151** (337)  | **151**                 | 97                          | 227                   | [Unicode][UNICODE] char ő for code **151** (hexadecimal)                  |
|                           37 | `ŗ` (ŗ)                   | U+0**157** (343)  | **157**                 | 9D                          | 235                   | [Unicode][UNICODE] char ŗ for code **157** (hexadecimal)                  |
|                           38 | `ţ` (ţ)                   | U+0**163** (355)  | **163**                 | A3                          | 243                   | [Unicode][UNICODE] char ţ for code **163** (hexadecimal)                  |
|                           39 | `ŧ` (ŧ)                   | U+0**167** (359)  | **167**                 | A7                          | 247                   | [Unicode][UNICODE] char ŧ for code **167** (hexadecimal)                  |
|                           40 | `Ý` (Ý)                   | U+00DD (221)      | 173                     | **AD**                      | 255                   | [EBCDIC 500][EBCDIC_500] char Ý for code **AD** (hexadecimal)             |
|                           41 | `Ź` (Ź)                   | U+0**179** (377)  | **179**                 | B3                          | 263                   | [Unicode][UNICODE] char Ź for code **179** (hexadecimal)                  |
|                           42 | `Ɓ` (Ɓ)                   | U+0**181** (385)  | **181**                 | B5                          | 265                   | [Unicode][UNICODE] char Ɓ for code **181** (hexadecimal)                  |
|                           43 | `Ƒ` (Ƒ)                   | U+0**191** (401)  | **191**                 | BF                          | 277                   | [Unicode][UNICODE] char Ƒ for code **191** (hexadecimal)                  |
|                           44 | `Á` (Á)                   | U+00C1 (**193**)  | **193**                 | C1                          | 301                   | [Unicode][UNICODE] char Á for code **193** (decimal)                      |
|                           45 | `Å` (Å)                   | U+00C5 (**197**)  | **197**                 | C5                          | 305                   | [Unicode][UNICODE] char Å for code **197** (decimal)                      |
|                           46 | `Ç` (Ç)                   | U+00C7 (**199**)  | **199**                 | C7                          | 307                   | [Unicode][UNICODE] char Ç for code **199** (decimal)                      |
|                           47 | `Ó` (Ó)                   | U+00D3 (**211**)  | **211**                 | D3                          | 323                   | [Unicode][UNICODE] char Ó for code **211** (decimal)                      |
|                           48 | `ÿ` (ÿ)                   | U+00FF (255)      | 223                     | **DF**                      | 337                   | [EBCDIC 500][EBCDIC_500] char ÿ for code **DF** (hexadecimal)             |
|                           49 | `ã` (ã)                   | U+00E3 (**227**)  | **227**                 | E3                          | 343                   | [Unicode][UNICODE] char ã for code **227** (decimal)                      |
|                           50 | `å` (å)                   | U+00E5 (**229**)  | **229**                 | E5                          | 345                   | [Unicode][UNICODE] char å for code **229** (decimal)                      |
|                           51 | `é` (é)                   | U+00E9 (**233**)  | **233**                 | E9                          | 351                   | [Unicode][UNICODE] char é for code **233** (decimal)                      |
|                           52 | `ï` (ï)                   | U+00EF (**239**)  | **239**                 | EF                          | 357                   | [Unicode][UNICODE] char ï for code **239** (decimal)                      |
|                           53 | `ñ` (ñ)                   | U+00F1 (**241**)  | **241**                 | F1                          | 361                   | [Unicode][UNICODE] char ñ for code **241** (decimal)                      |
|                           54 | `û` (û)                   | U+00FB (**251**)  | **251**                 | FB                          | 373                   | [Unicode][UNICODE] char û for code **251** (decimal)                      |
|                           55 | `ɗ` (ɗ)                   | U+0**257** (599)  | **257**                 | 101                         | 401                   | [Unicode][UNICODE] char ɗ for code **257** (hexadecimal)                  |
|                           56 | `ɣ` (ɣ)                   | U+0**263** (611)  | **263**                 | 107                         | 407                   | [Unicode][UNICODE] char ɣ for code **263** (hexadecimal)                  |
|                           57 | `č` (č)                   | U+010D (**269**)  | **269**                 | 10D                         | 415                   | [Unicode][UNICODE] char č for code **269** (decimal)                      |
|                           58 | `ɱ` (ɱ)                   | U+0**271** (625)  | **271**                 | 10F                         | 417                   | [Unicode][UNICODE] char ɱ for code **271** (hexadecimal)                  |
|                           59 | `ĕ` (ĕ)                   | U+0115 (**277**)  | **277**                 | 115                         | 425                   | [Unicode][UNICODE] char ĕ for code **277** (decimal)                      |
|                           60 | `ę` (ę)                   | U+0119 (**281**)  | **281**                 | 119                         | 431                   | [Unicode][UNICODE] char ę for code **281** (decimal)                      |
|                           61 | `ě` (ě)                   | U+011B (**283**)  | **283**                 | 11B                         | 433                   | [Unicode][UNICODE] char ě for code **283** (decimal)                      |
|                           62 | `ĥ` (ĥ)                   | U+0125 (**293**)  | **293**                 | 125                         | 445                   | [Unicode][UNICODE] char ĥ for code **293** (decimal)                      |
|                           63 | `Ǐ` (Ǐ)                   | U+01CF (**463**)  | 307                     | 133                         | **463**               | [Unicode][UNICODE] char Ǐ for code **463** (decimal)                      |
|                           64 | `Ǔ` (Ǔ)                   | U+01D3 (**467**)  | 311                     | 137                         | **467**               | [Unicode][UNICODE] char Ǔ for code **467** (decimal)                      |
|                           65 | `Ǘ` (Ǘ)                   | U+01D7 (**471**)  | 313                     | 139                         | **471**               | [Unicode][UNICODE] char Ǘ for code **471** (decimal)                      |
|                           66 | `Ǜ` (Ǜ)                   | U+01DB (**475**)  | 317                     | 13D                         | **475**               | [Unicode][UNICODE] char Ǜ for code **475** (decimal)                      |
|                           67 | `ŋ` (ŋ)                   | U+014B (**331**)  | **331**                 | 14B                         | 513                   | [Unicode][UNICODE] char ŋ for code **331** (decimal)                      |
|                           68 | `ȉ` (ȉ)                   | U+0209 (**521**)  | 337                     | 151                         | **521**               | [Unicode][UNICODE] char ȉ for code **521** (decimal)                      |
|                           69 | `ś` (ś)                   | U+015B (**347**)  | **347**                 | 15B                         | 533                   | [Unicode][UNICODE] char ś for code **347** (decimal)                      |
|                           70 | `ŝ` (ŝ)                   | U+015D (**349**)  | **349**                 | 15D                         | 535                   | [Unicode][UNICODE] char ŝ for code **349** (decimal)                      |
|                           71 | `š` (š)                   | U+0161 (**353**)  | **353**                 | 161                         | 541                   | [Unicode][UNICODE] char š for code **353** (decimal)                      |
|                           72 | `ȣ` (ȣ)                   | U+0223 (**547**)  | 359                     | 167                         | **547**               | [Unicode][UNICODE] char ȣ for code **547** (decimal)                      |
|                           73 | `ů` (ů)                   | U+016F (**367**)  | **367**                 | 16F                         | 557                   | [Unicode][UNICODE] char ů for code **367** (decimal)                      |
|                           74 | `ŵ` (ŵ)                   | U+0175 (**373**)  | **373**                 | 175                         | 565                   | [Unicode][UNICODE] char ŵ for code **373** (decimal)                      |
|                           75 | `Ż` (Ż)                   | U+017B (**379**)  | **379**                 | 17B                         | 573                   | [Unicode][UNICODE] char Ż for code **379** (decimal)                      |
|                           76 | `ſ` (ſ)                   | U+017F (**383**)  | **383**                 | 17F                         | 577                   | [Unicode][UNICODE] char ſ for code **383** (decimal)                      |
|                           77 | `ƅ` (ƅ)                   | U+0185 (**389**)  | **389**                 | 185                         | 605                   | [Unicode][UNICODE] char ƅ for code **389** (decimal)                      |
|                           78 | `ƍ` (ƍ)                   | U+018D (**397**)  | **397**                 | 18D                         | 615                   | [Unicode][UNICODE] char ƍ for code **397** (decimal)                      |
|                           79 | `Ё` (Ё)                   | U+0**401** (1025) | **401**                 | 191                         | 621                   | [Unicode][UNICODE] char Ё for code **401** (hexadecimal)                  |
|                           80 | `ƙ` (ƙ)                   | U+0199 (**409**)  | **409**                 | 199                         | 631                   | [Unicode][UNICODE] char ƙ for code **409** (decimal)                      |
|                           81 | `ƣ` (ƣ)                   | U+01A3 (**419**)  | **419**                 | 1A3                         | 643                   | [Unicode][UNICODE] char ƣ for code **419** (decimal)                      |
|                           82 | `ƥ` (ƥ)                   | U+01A5 (**421**)  | **421**                 | 1A5                         | 645                   | [Unicode][UNICODE] char ƥ for code **421** (decimal)                      |
|                           83 | `ʑ` (ʑ)                   | U+0291 (**657**)  | 431                     | 1AF                         | **657**               | [Unicode][UNICODE] char ʑ for code **657** (decimal)                      |
|                           84 | `Ʊ` (Ʊ)                   | U+01B1 (**433**)  | **433**                 | 1B1                         | 661                   | [Unicode][UNICODE] char Ʊ for code **433** (decimal)                      |
|                           85 | `й` (й)                   | U+0**439** (1081) | **439**                 | 1B7                         | 667                   | [Unicode][UNICODE] char й for code **439** (hexadecimal)                  |
|                           86 | `ƻ` (ƻ)                   | U+01BB (**443**)  | **443**                 | 1BB                         | 673                   | [Unicode][UNICODE] char ƻ for code **443** (decimal)                      |
|                           87 | `щ` (щ)                   | U+0**449** (1097) | **449**                 | 1C1                         | 701                   | [Unicode][UNICODE] char щ for code **449** (hexadecimal)                  |
|                           88 | `ˇ` (ˇ)                   | U+02C7 (**711**)  | 457                     | 1C9                         | **711**               | [Unicode][UNICODE] char ˇ for code **711** (decimal)                      |
|                           89 | `Ǎ` (Ǎ)                   | U+01CD (**461**)  | **461**                 | 1CD                         | 715                   | [Unicode][UNICODE] char Ǎ for code **461** (decimal)                      |
|                           90 | `ѣ` (ѣ)                   | U+0**463** (1123) | **463**                 | 1CF                         | 717                   | [Unicode][UNICODE] char ѣ for code **463** (hexadecimal)                  |
|                           91 | `ѧ` (ѧ)                   | U+0**467** (1127) | **467**                 | 1D3                         | 723                   | [Unicode][UNICODE] char ѧ for code **467** (hexadecimal)                  |
|                           92 | `ǟ` (ǟ)                   | U+01DF (**479**)  | **479**                 | 1DF                         | 737                   | [Unicode][UNICODE] char ǟ for code **479** (decimal)                      |
|                           93 | `ǧ` (ǧ)                   | U+01E7 (**487**)  | **487**                 | 1E7                         | 747                   | [Unicode][UNICODE] char ǧ for code **487** (decimal)                      |
|                           94 | `ǫ` (ǫ)                   | U+01EB (**491**)  | **491**                 | 1EB                         | 753                   | [Unicode][UNICODE] char ǫ for code **491** (decimal)                      |
|                           95 | `ҙ` (ҙ)                   | U+0**499** (1177) | **499**                 | 1F3                         | 763                   | [Unicode][UNICODE] char ҙ for code **499** (hexadecimal)                  |
|                           96 | `Ƿ` (Ƿ)                   | U+01F7 (**503**)  | **503**                 | 1F7                         | 767                   | [Unicode][UNICODE] char Ƿ for code **503** (decimal)                      |
|                           97 | `ǽ` (ǽ)                   | U+01FD (**509**)  | **509**                 | 1FD                         | 775                   | [Unicode][UNICODE] char ǽ for code **509** (decimal)                      |
|                           98 | `ԡ` (ԡ)                   | U+0**521** (1313) | **521**                 | 209                         | 1011                  | [Unicode][UNICODE] char ԡ for code **521** (hexadecimal)                  |
|                           99 | `ȋ` (ȋ)                   | U+020B (**523**)  | **523**                 | 20B                         | 1013                  | [Unicode][UNICODE] char ȋ for code **523** (decimal)                      |
|                          100 | `Ћ` (Ћ)                   | U+040B (**1035**) | 541                     | 21D                         | **1035**              | [Unicode][UNICODE] char Ћ for code **1,035** (decimal)                    |

### 2.3  Alias digits ###

Alias digits are shortcuts of ComPriFacNot [basic numbers][#BASIC_NUMBERS] and can for their part be
used as digits of [extended bases][#EXTENDED_BASES].

The association of [alias digits][#ALIAS_DIGITS] to [basic numbers][#BASIC_NUMBERS] is biunique,
that means there are no two ore more different alias digits to the very same
[basic number][#BASIC_NUMBERS].

But it is possible that one and the same [basic number][#BASIC_NUMBERS], that has no association to
an [alias digit][#ALIAS_DIGITS], can be substituted by two ore more
[extended numbers][#EXTENDED_NUMBERS] with different combinations of [alias digits][#ALIAS_DIGITS]
and [basic digits][#BASIC_DIGITS]: The decimal number 20 has the ComPriFacNot
[basic number][#BASIC_NUMBERS] 52², and both for 52 → A and for 2² → 4 there is respectively an
[alias digit][#ALIAS_DIGITS], so there are two [extended numbers][#EXTENDED_NUMBERS],
namely A2 and 54.

It's recommended, on substituting of [basic numbers][#BASIC_NUMBERS] by
[extended numbers][#EXTENDED_NUMBERS] to process the aliases list in descending order - sort by the
decimal value -, so that every substitution run result in the same
[extended number][#EXTENDED_NUMBERS], and it's not left to chance, if - to stick with the example
above - the ComPriFacNot [basic number][#BASIC_NUMBERS] 52² is substituted by
[extended number][#EXTENDED_NUMBERS] A2 or 54.

Alias digits, sort by

1. Decimal digits
2. Latin letters (first lexical, then by Unicode#, that is first capital letters without
   diacriticals, then small letters without diacriticals, last letters with diacriticals)
3. Special characters by Unicode#

| Com­Pri­Fac­Not alias digit | Uni­code#      | Underlying Com­Pri­Fac­Not [basic number][#BASIC_NUMBERS] | Correspondence in decimal system | Correspondence in hexadecimal system | Origin                                       |
|:------------------------:|---------------|-------------------------------------------------------:|---------------------------------:|-------------------------------------:|----------------------------------------------|
| `4` (4)                  | U+0034 (52)   | 2²                                                     | 4                                | 4                                    | Decimal digit 4                              |
| `6` (6)                  | U+0036 (54)   | 32                                                     | 6                                | 6                                    | Decimal digit 6                              |
| `8` (8)                  | U+0038 (56)   | 2³                                                     | 8                                | 8                                    | Decimal digit 8                              |
| `9` (9)                  | U+0039 (57)   | 3²                                                     | 9                                | 9                                    | Decimal digit 9                              |
| `A` (A)                  | U+0041 (65)   | 52                                                     | 10                               | A                                    | Hexadecimal digit A                          |
| `Ā` (Ā)                  | U+0100 (256)  | 2⁸                                                     | 256                              | 100                                  | Character Ā for Unicode# 256 (decimal)       |
| `Ȁ` (Ȁ)                  | U+0200 (512)  | 2⁹                                                     | 512                              | 200                                  | Character Ȁ for Unicode# 512 (decimal)       |
| `C` (C)                  | U+0043 (67)   | 32²                                                    | 12                               | C                                    | Hexadecimal digit C                          |
| `E` (E)                  | U+0045 (69)   | 72                                                     | 14                               | E                                    | Hexadecimal digit E                          |
| `F` (F)                  | U+0046 (70)   | 53                                                     | 15                               | F                                    | Hexadecimal digit F                          |
| `G` (G)                  | U+0047 (71)   | 2³⁰                                                    | 1,024³                           | 4000,0000                            | SI prefix GiBi (Gi)                          |
| `g` (g)                  | U+0067 (103)  | 5⁹2⁹                                                   | 10⁹                              | 3B9A,CA00                            | SI prefix Giga (G)                           |
| `h` (h)                  | U+0068 (104)  | 5²2²                                                   | 100                              | 64                                   | SI prefix Hekto                              |
| `K` (K)                  | U+004B (75)   | 2¹⁰                                                    | 1,024                            | 400                                  | SI prefix Kibi (Ki)                          |
| `k` (k)                  | U+006B (107)  | 5³2³                                                   | 1,000                            | 3E8                                  | SI prefix Kilo                               |
| `M` (M)                  | U+004D (77)   | 2²⁰                                                    | 1,024²                           | 10,0000                              | SI prefix MeBi (Mi)                          |
| `m` (m)                  | U+006D (109)  | 5⁶2⁶                                                   | 10⁶                              | F,4240                               | SI prefix Mega (M)                           |
| `P` (P)                  | U+0050 (80)   | 2⁵⁰                                                    | 1,024⁵                           | 4,000,000,0000                       | SI prefix PeBi (Pi)                          |
| `p` (p)                  | U+0070 (112)  | 5¹⁵2¹⁵                                                 | 10¹⁵                             | 3,8D7E,A4C6,8000                     | SI prefix Peta (P)                           |
| `Q` (Q)                  | U+0051 (81)   | 2⁴                                                     | 16                               | 10                                   | Base64 digit Q for code 16 (decimal)         |
| `T` (T)                  | U+0054 (84)   | 2⁴⁰                                                    | 1,024⁴                           | 100,0000,0000                        | SI prefix TeBi (Ti)                          |
| `t` (t)                  | U+0074 (116)  | 5¹²2¹²                                                 | 10¹²                             | E8,D4A5,1000                         | SI prefix Tera (T)                           |
| `W` (W)                  | U+0057 (87)   | 2⁵                                                     | 32                               | 20                                   | Base62 digit W for code 32 (decimal)         |
| `X` (X)                  | U+0058 (88)   | 2⁶⁰                                                    | 1,024⁶                           | 1000,0000,0000,0000                  | SI prefix ExBi (Ei)                          |
| `x` (x)                  | U+0078 (120)  | 5¹⁸2¹⁸                                                 | 10¹⁸                             | DE0,B6B3,A764,0000                   | SI prefix Exa (E)                            |
| `Y` (Y)                  | U+0059 (89)   | 2⁸⁰                                                    | 1,024⁸                           | 1,0000,0000,0000,0000,0000           | SI prefix YoBi (Yi)                          |
| `y` (y)                  | U+0079 (121)  | 5²⁴2²⁴                                                 | 10²⁴                             | ???                                  | SI prefix Yotta (Y)                          |
| `Z` (Z)                  | U+005A (90)   | 2⁷⁰                                                    | 1,024⁷                           | 40,0000,0000,0000,0000               | SI prefix ZeBi (Zi)                          |
| `z` (z)                  | U+007A (122)  | 5²¹2²¹                                                 | 10²¹                             | ???                                  | SI prefix Zetta (Z)                          |
| `@` (@)                  | U+0040 (64)   | 2⁶                                                     | 64                               | 40                                   | Character @ for Unicode# 64 (decimal)        |
| `Ø` (Ø)                  | U+00D8 (216)  | 2⁷                                                     | 128                              | 80                                   | Character Ø in EBCDIC 500 code 128 (decimal) |
| `Ⅼ` (Ⅼ)                  | U+216C (8556) | 5²2                                                    | 50                               | 32                                   | Latin digit Ⅼ                                |
| `Ð` (Ð)                  | U+0110 (272)  | 5³2²                                                   | 500                              | 1F4                                  | Römische Ziffer Ⅾ - Unicode U+216E (8558) -; to avoid confusion with base digit D - Unicode# U+0044 (68) - the char Ⅾ (Unicode U+216E (8558) is **not** used! |
| `ↁ` (ↁ)                 | U+2181 (8577) | 5⁴2³                                                   | 5,000                             | 1388                                 | Latin digit ↁ                                |
| `ↂ` (ↂ)                | U+2182 (8578) | 5⁴2⁴                                                   | 10,000                            | 2710                                 | Latin digit ↂ                               |
| `ↇ` (ↇ)                 | U+2187 (8583) | 5⁵2⁴                                                   | 50,000                            | C350                                 | Latin digit ↇ                                |
| `ↈ` (ↈ)                | U+2188 (8584) | 5⁵2⁵                                                   | 100,000                           | 1,86A0                               | Latin digit ↈ                                |

### 2.4  Unused chars ###

> __ALL STATEMENTS WITHOUT GUARANTEE!!!__

Following characters are intentionally currently not used by ComPriFacNot as [Digits][#DIGITS],
neither as [Basic][#BASIC_DIGITS] nor as [Alias digits][#ALIAS_DIGITS]:

| Character   | Uni­code#                    | Reason for nonuse                                                                                                                              |
|:-----------:|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| `⁰` (⁰)     | U+2070 (8304)               | Use as decimal digit 0 in [exponents][#DEFAULT_NOTATION]                                                                                       |
| `¹` (¹)     | U+00B9 (185)                | Use as decimal digit 1 in [exponents][#DEFAULT_NOTATION]                                                                                       |
| `²` (²)     | U+00B2 (178)                | Use as decimal digit 2 in [exponents][#DEFAULT_NOTATION]                                                                                       |
| `³` (³)     | U+00B3 (179)                | Use as decimal digit 3 in [exponents][#DEFAULT_NOTATION]                                                                                       |
| `⁴` (⁴)     | U+2074 (8308)               | Use as decimal digit 4 in [exponents][#DEFAULT_NOTATION]                                                                                       |
| `⁵` (⁵)     | U+2075 (8309)               | Use as decimal digit 5 in [exponents][#DEFAULT_NOTATION]                                                                                       |
| `⁶` (⁶)     | U+2076 (8310)               | Use as decimal digit 6 in [exponents][#DEFAULT_NOTATION]                                                                                       |
| `⁷` (⁷)     | U+2077 (8311)               | Use as decimal digit 7 in [exponents][#DEFAULT_NOTATION]                                                                                       |
| `⁸` (⁸)     | U+2078 (8312)               | Use as decimal digit 8 in [exponents][#DEFAULT_NOTATION]                                                                                       |
| `⁹` (⁹)     | U+2079 (8313)               | Use as decimal digit 9 in [exponents][#DEFAULT_NOTATION]                                                                                       |
| `Ⅾ` (Ⅾ)     | U+216E (8558)              | Risk of confusion with the [Basic digit][#BASIC_DIGITS] D, Unicode# U+0044 (68)                                                                |
| `ď` (ď)     | U+010F (271)                | Risk of confusion with a combination of the char d and an apostroph (´)                                                                        |
| `Ë` (Ë)     | U+00CB (203)                | Risk of confusion with the [Basic digit][#BASIC_DIGITS] Ё, Unicode# U+0401 (1025)                                                              |
| `e` (e)     | U+0065 (101)                | Risk of confusion with the [Mathematical constant *e*][E_MATHEMATICAL_CONSTANT] (≈ 2,71828183...)                                              |
| `ı` (ı)     | U+0131 (305)                | Risk of confusion with the [Basic digits][#BASIC_DIGITS] 1 and l - Unicode# U+006C (108) -                                                     |
| `ї` (ї)     | U+0457 (1111)               | Risk of confusion with the [Basic digits][#BASIC_DIGITS] ï - Unicode# U+00EF (239) -                                                           |
| `ĳ` (ĳ)     | U+0133 (307)                | Risk of confusion with a combination of the [Basic digits][#BASIC_DIGITS] i - Unicode# U+0069 (105) - and the char j - Unicode# U+006A (106) - |
| `L` (L)     | U+004C (76)                 | Risk of confusion with the [Alias digit][#ALIAS_DIGITS] Ⅼ, Unicode# U+216C (8556)                                                              |
| `Ľ` (Ľ)     | U+013D (317)                | Risk of confusion with the [Basic digit][#BASIC_DIGITS] Ĺ, Unicode# U+0139 (313)                                                               |
| `ǉ` (ǉ)     | U+01C9 (457)                | Risk of confusion with the [Basic digit][#BASIC_DIGITS] l - Unicode# U+006C (108) - and the char j - Unicode# U+006A (106) -                   |
| `ŉ` (ŉ)     | U+0149 (329)                | Risk of confusion with a combination of an apostroph (´) and the [Basic digit][#BASIC_DIGITS] n, Unicode# U+006E (110)                         |
| `O` (O)     | U+004F (79)                 | Risk of confusion with the [Basic digit][#BASIC_DIGITS] 0, Unicode# U+0030 (48)                                                                |
| `Ư` (Ư)     | U+01AF (431)                | Risk of confusion with a combination of the letter U - Unicode# U+0055 (85) - and an apostroph (´)                                             |
| `Ձ` (Ձ)     | U+0541 (1345)               | Risk of confusion with the [Basic digit][#BASIC_DIGITS] 2 - Unicode# U+0032 (50) -                                                             |
| `Ʒ` (Ʒ)     | U+01B7 (439)                | Risk of confusion with the [Basic digit][#BASIC_DIGITS] 3 - Unicode# U+0033 (51) -                                                             |
| `ȝ` (ȝ)     | U+021D (541)                | Risk of confusion with the [Basic digit][#BASIC_DIGITS] 3 - Unicode# U+0033 (51) -                                                             |
| `ǁ` (ǁ)     | U+01C1 (449)                | Risk of confusion with a combination of two pipes (|) - Unicode# U+007C (124) -                                                                |
| `б` (б)     | U+0431 (1073)               | Risk of confusion with the [Alias digit][#ALIAS_DIGITS] 6 - Unicode# U+0036 (54) -                                                             |
| ` ܑ ` ( ܑ)     | U+0711 (1809)               | Combining char (markup without extra width), needs a preceiding char and can be confused with other chars                                      |
| `£` (£)     | U+00A3 (163)                | Risk of confusion with the Britain currency unit pound                                                                                         |
| `§` (§)     | U+00A7 (167)                | Reserved for possibly future use                                                                                                               |
| `·` (·)     | U+00B7 (183)                | Reserved for possibly future use                                                                                                               |
| `µ` (µ)     | U+00B5 (181)                | Reserved for possibly future use                                                                                                               |
| `¿` (¿)     | U+00BF (191)                | Reserved for possibly future use                                                                                                               |
| *diverse*   | U+0300 (768) - U+036F (879) | Combining diacritical chars need a preceding char and can be confused with other chars                                                         |
| *invisible* | U+00AD (173)                | Char (soft hyphen) is visible in few editors only                                                                                              |

## 3  Bases ##

There are two kinds of bases:

- [Basic bases][#BASIC_BASES] and
- [Extended bases][#EXTENDED_BASES]

### 3.1  Basic bases ###

A basic base is a prime number exclusively.

It is either

- a [ComPriFacNot basic digit][#BASIC_DIGITS] or
- a prime number, notated in a different number system than ComPriFacNot

The notation of not ComPriFacNot basic digits is done with round brackets as follows:

| Number system | Notation                        | Beispiel |
|---------------|---------------------------------|----------|
| Decimal       | (#&lt;_Decimal number_&gt;)     | (#127)   |
| Hexadecimal   | ($&lt;_Hexadecimal number_&gt;) | ($ABC)   |
| Oktal         | (0&lt;_Oktal number_&gt;)       | (0127)   |

For better readability, groups of three digits for decimal numbers and groups of four digits for
hexadecimal numbers can be separated with an underscore (_) each (in the style of the Java
programming language):

| Number system | Notation                        | Beispiel |
|---------------|---------------------------------|----------|
| Decimal       | (#&lt;_Decimal number_&gt;)     | (#1_237) |
| Hexadecimal   | ($&lt;_Hexadecimal number_&gt;) | ($A_BCD) |

The use of periods or commas as grouping characters for decimal numbers was deliberately avoided, as
this can be interpreted differently depending on the I18N locale (e. g. in the USA a comma is common
as a grouping character and a period as a decimal separator, in Germany exactly reversed - that
could result in mistakes on cross I18N data exchanges).

The use of spaces as the usual grouping characters for hexadecimal numbers was also deliberately
avoided, since ComPriFacNot numbers do not contain any spaces strictly.

Hexadecimal numbers are notated in capital (upper case) letters.

### 3.2  Extended bases ###

An extended base can be either

- a [basic base][#BASIC_BASES] or
- a [ComPriFacNot alias digit][#ALIAS_DIGITS].

## 4  Exponents ##

The exponent 1 is omitted.

### 4.1  Standard notation ###

Exponents from 2 on are written with superscript characters in decimal format. For better
readability, exponents from 1,000 on can use the macron "¯" - Unicode# U+00AF (175) - as a grouping
character of 3 digits each:

| Exponent (decimal)   | Notation       | Unicode#                                                            |
|---------------------:|---------------:|---------------------------------------------------------------------|
| 1                    | _&lt;no&gt;_   | ./.                                                                 |
| 2                    | ²              | U+00B2 (178)                                                        |
| 3                    | ³              | U+00B3 (179)                                                        |
| 4                    | ⁴              | U+2074 (8308)                                                       |
| 5                    | ⁵              | U+2075 (8309)                                                       |
| 6                    | ⁶              | U+2076 (8310)                                                       |
| 7                    | ⁷              | U+2077 (8311)                                                       |
| 8                    | ⁸              | U+2078 (8312)                                                       |
| 9                    | ⁹              | U+2079 (8313)                                                       |
| 10                   | ¹⁰             | U+00B9 (185) U+2070 (8304)                                          |
| 11                   | ¹¹             | U+00B9 (185) U+00B9 (185)                                           |
...
| 999                  | ⁹⁹⁹            | U+2079 (8313) U+2079 (8313) U+2079 (8313)                           |
| 1,000                | ¹¯⁰⁰⁰          | U+00B9 (185) U+00AF (175) U+2070 (8304) U+2070 (8304) U+2070 (8304) |
...

The superscription is made using Unicode characters explicitly and **must not** be made using HTML
tags such as ```<sup>532</sup>``` so that ComPriFacNot stays independent of HTML.

### 4.2  Alternate notation ###

Alternatively, the exponent can also be specified in ComPriFacNot format by using the Karet
character ("^") and followed by the ComPriFacNot-formatted exponent in brackets without spaces.

#### 4.2.1  Example ####

> ^(532²)

is identical to

> ⁶⁰

As part of a [basic component][#BASIC_COMPONENTS] the [ComPriFacNot number][#NUMBERS] must be a
[basic number][#BASIC_NUMBERS]; as part of a [extended component][#EXTENDED_COMPONENTS] it can be a
[extended number][#EXTENDED_NUMBERS] also.

As the [default notation][#DEFAULT_NOTATION] (with superscripted decimal numbers) is significant
more compact, and as the C in ComPriFacNot describes the aim of an as compact as possible notation,
it is recommended as output format; the [alternate notation][#ALTERNATE_NOTATION] (with Karet sign
"^" and bracketed ComPriFacNot number) should be used as input format at best, e. g. in an input
form field.

## 5  Components ##

There are two kinds of components:

- [Basic components][#BASIC_COMPONENTS] and
- [Extended components][#EXTENDED_COMPONENTS]

### 5.1  Basic components ###

A basic component consists of either

- a [basic base][#BASIC_BASES] solely (no power, thus without [exponent][#EXPONENTS]) or
- a power, consisting of a [basic base][#BASIC_BASES] and an [exponent][#EXPONENTS]

At powers there are no spaces between the [basic bases][#BASIC_BASES] and the
[exponents][#EXPONENTS].

Examples for basic components without powers:

- 2
- 3
- 5
- 7
- B
- D
- (#127)
- ($ABC)

Examples for basic components with powers:

- 2²
- 3²
- 2³
- (#127)²
- ($ABC)³

### 5.2  Extended components ###

An extended component consists of either

- a [basic component][#BASIC_COMPONENTS] or
- an [extended base][#EXTENDED_BASES] (no power, thus no [exponent][#EXPONENTS]) or
- a power, consisting a [extended base][#EXTENDED_BASES] and an [exponent][#EXPONENTS]

Examples for extended components (without [basic components][#BASIC_COMPONENTS]) without powers:

- 4
- 6
- 8
- 9

Examples for extended components (without [basic components][#BASIC_COMPONENTS]) with powers:

- 4²
- 6³
- 8²
- 9³

## 6  Numbers ##

### 6.1  Natural numbers ###

This chapter describes the notation of [natural numbers (ℕ)][NATURAL_NUMBERS]. The mathematics
distinguishes between natural numbers with (ℕ₀) and without 0 (ℕ₁). Natural numbers in context of
ComPriFacNot are all non-negative integers, thus all positive integers plus the 0 (ℕ₀).

Unlike [sign value notation][SIGN_VALUE_NOTATION] at ComPriFacNot the [components][#COMPONENTS] of a
number are not summated (added), but multiplied.

A natural number has following composition:

> &lt;_Component #1_&gt;[&lt;_Component #2_&gt;[&lt;_Component #3_&gt;[...&lt;_Component #n_&gt;]]]

Between each of the [components][#COMPONENTS] no space is used.

As the [components][#COMPONENTS] are multiplied, the order of the [components][#COMPONENTS] does not
matter from a mathematically point of view ([commutative property][COMMUTATIVE_PROPERTY]), but in
the sense of uniformity in the notation it is recommend to order the components descending by their
digit values, regardless of wheather it is a [basic digit][#BASIC_DIGITS] or
[alias digit][#ALIAS_DIGITS] and wheather it has an exponent or not, that means e. g. first the
[cmponents][#COMPONENTS] based on the digit 5, then on the digit 4, then on 3 and at last on 2.

### 6.2  Sign ###

A sign can be:

- "+" (plus sign) for positive numbers
- "-" (minus sign) für negative numbers

The plus sign for positive numbers and 0 can be omitted.

### 6.3  Integers ###

[Integers (ℤ)][INTEGER] consists of an optional sign and a
[ℕ₀ natural number including 0][#NATURAL_NUMBERS] and have following composition:

> [&lt;_Sign_&gt;]&lt;_Natural Number_&gt;

The sign for positive numbers and the 0 can be omitted.

### 6.4  Rational numbers ###

[Rational numbers (ℚ)][RATIONAL_NUMBERS] are quotients of two [integers][#INTEGERS], where the
divisor (denominator) must not be 0.

Rational numbers are called fraction numbers also.

#### 6.4.1  Sham fractions ####

Is the absolute value of a quotient an [integer][#INTEGERS], e. g. if the divisor (denominator) is a
1 or -1, or if the absolute value of the dividend (numerator) is a multiple of the absolute value of the divisor (denominator), then the quotient is a sham fraction. In this case, the fraction can be condensed to an
[integer][#INTEGERS]:

```diff
6
─ = 6 : 2 = 3
2
```

#### 6.4.2  Proper fractions ####

If the absolute value of a quotient is smaller than 1, that means if the absolute value of the
dividend (numeral) is smaller than the absolute value of the divisor (denominator), then the
quotient is a proper fraction:

```diff
2
─ = 2 : 3 < 1
3
```

#### 6.4.3  Mixed numbers ####

If the quotient is greater than 1, that means if the absolute value of the dividend (numeral) is
greater than the absolute value of the divisor (denominator), then the dividend (numeral) can be
split into a sum, whereas one summand is a multiple of the absolute value of the divisor
(denominator), e. g.

```diff
7   6 + 1   6   1       1     1
─ = ───── = ─ + ─ = 3 + ─ = 3 ─
2     2     2   2       2     2
```

In this case the quotient is a mixed number, consistent of an [integer][#INTEGERS] and a
[proper fraction][#PROPER_FRACTIONS].

#### 6.4.4  Mathematical notation ####

Mathematical notation of a [proper fraction][#PROPER_FRACTIONS]:

```diff
  <Numeral>
─────────────
<Denominator>
```

or

```diff
<Numeral> : <Denominator>
```

Mathematical notation of a [mixed number][#MIXED_NUMBERS]:

```diff
            <Numeral>
<Integer> ─────────────
          <Denominator>
```

or

```diff
<Integer> + <Numeral> : <Denominator>
```

#### 6.4.5  Positive fractions ####

In ComPriFacNot positive fractions are notated as follows:

> [&lt;_Natural number_&gt;"+"]&lt;_Numeral_&gt;/&lt;_Denominator_&gt;

The [natural number][#NATURAL_NUMBERS] and the plus sign in front of the fraction can be omitted, if
it is a 0.

The following applies to &lt;_Numeral_&gt; and &lt;_Denominator_&gt;:

- if they are [natural number][#NATURAL_NUMBERS], they need not to be bracketed; at ComPriFacNot the
  implicitly multiplication of the adjacent [components][#COMPONENTS] has a higher
  [precedence][PRECEDENCE] than the explicitly divison, signaled by the division sign "/"
- if they are [rational numbers][#RATIONAL_NUMBERS], but no [natural numbers][#NATURAL_NUMBERS],
  that means if they consist of a fraction, they must be bracketed

There is no use of spaces neither in front of nor after the plus sign ("+"), the divison sign ("/")
nor brackets.

Examples:

- 2/753
- 5+2/753
- (1/2)/753
- 5+(1/2)/753
- 5+2/(1/753)
- 5+(1/2)/(1/753)
- 5+(1+2/3)/(2+1/(3+2/3))

#### 6.4.6  Negative fractions ####

In ComPriFacNot negative fractions are notated as follows:

> "-"["("]&lt;_Natural number_&gt;"+"&lt;_Numeral_&gt;/&lt;_Denominator_&gt;[")"]

The bracket after the leading minus sign and the trailing bracket can be omitted, if the
[natural number][#NATURAL_NUMBERS] is a 0; in this case, the [natural number][#NATURAL_NUMBERS] and
the plus sign in front of the fraction can be omitted.

The following applies to &lt;_Numeral_&gt; and &lt;_Denominator_&gt;:

- if they are [natural number][#NATURAL_NUMBERS], they need not to be bracketed; at ComPriFacNot the
  implicitly multiplication of the adjacent [components][#COMPONENTS] has a higher
  [precedence][PRECEDENCE] than the explicitly divison, signaled by the division sign "/"
- if they are [rational numbers][#RATIONAL_NUMBERS], but no [natural numbers][#NATURAL_NUMBERS],
  that means if they consist of a fraction, they must be bracketed

There is no use of spaces neither in front of nor after the plus sign ("+"), the minus sign ("-"),
the divison sign ("/") nor brackets.

Examples:

- -2/753
- -(5+2/753)
- -(1/2)/753
- -(5+(1/2)/753)
- -(5+2/(1/753))
- -(5+(1/2)/(1/753))
- -(5+(1+2/3)/(2+1/(3+2/3)))

### 6.5  Notations ###

For each of all types of numbers ([natural numbers][#NATURAL_NUMBERS], [integers][#INTEGERS] and
[rationale numbers][#RATIONAL_NUMBERS]) there are two notations of the [numbers][#NUMBERS]:

- [basic numbers][#BASIC_NUMBERS] and
- [extended numbers][#EXTENDED_NUMBERS]

#### 6.5.1  Basic numbers ####

Basic numbers explicitly consist of [basic components][#BASIC_COMPONENTS], that explicitly consist
of [basic bases][#BASIC_BASES] (that explicitly consist of [basic digits][#BASIC_DIGITS]) and
possibly [exponents][#EXPONENTS].

This notation is recommended for mechanical (not necessarily human-readable) purposes (e. g. as
exchange format for different computer systems or when saving to a data storage or a database
table). As no [alias digits][#ALIAS_DIGITS] are allowed here, the translation step from respecively
to [alias digits][#ALIAS_DIGITS] is omitted as well for the requesting as the responding system.

#### 6.5.2  Extended numbers ####

Extended numbers consist of [extended components][#EXTENDED_COMPONENTS], that consist of
[extended bases][#EXTENDED_BASES] (that consist of [basic digits][#BASIC_DIGITS] and
[alias digits][#ALIAS_DIGITS]) and possibly [exponents][#EXPONENTS].

This notation is recommende for human-readable purposes (e. g. display on the screen or use in texts
like documents or books).

#### 6.5.3  Examples ####

##### 6.5.3.1  Natural numbers including 0 #####

| Decimal number | Hexadecimal number | ComPriFacNot [basic number][#BASIC_NUMBERS] | ComPriFacNot [extended number][#EXTENDED_NUMBERS] | Remarks |
|------------:|----------------:|-----------------|-----------|---|
|           0 | `0` | 0 | 0 |
|           1 | `1` | 1 | 1 |
|           2 | `2` | 2 | 2 |
|           3 | `3` | 3 | 3 |
|           4 | `4` | 2² | 4 |
|           5 | `5` | 5 | 5 |
|           6 | `6` | 32 | 6 |
|           7 | `7` | 7 | 7 |
|           8 | `8` | 2³ | 8 |
|           9 | `9` | 3² | 9 |
|          10 | `A` | 52 | A |
|          11 | `B` | B | B |
|          12 | `C` | 32² | C |
|          13 | `D` | D | D |
|          14 | `E` | 72 | E |
|          15 | `F` | 53 | F |
|          16 | `10` | 2⁴ | Q |
|          17 | `11` | H | H |
|          18 | `12` | 3²2 | 92 |
|          19 | `13` | J | J |
|          20 | `14` | 52² | A2 |
|          21 | `15` | 73 | 73 |
|          22 | `16` | B2 | B2 |
|          23 | `17` | N | N |
|          32 | `20` | 2⁵ | W |
|          50 | `32` | 5²2 | Ⅼ |
|          64 | `40` | 2⁶ | @ |
|         100 | `64` | 5²2² | h |
|         128 | `80` | 2⁷ | Ø |
|         256 | `100` | 2⁸ | Ā |
|         500 | `1F4` | 5³2² | Ⅾ |
|         512 | `200` | 2⁹ | Ȁ |
|       1,000 | `3E8` | 5³2³ | k |
|       1,024 | `400` | 2¹⁰ | K |
|       5,000 | `1388` | 5⁴2³ | ↁ |
|      10,000 | `2710` | 5⁴2⁴ | ↂ |
|      50,000 | `C350` | 5⁵2⁴ | ↇ |
|     100,000 | `1,86A0` | 5⁵2⁵ | ↈ |
|         10⁶ | `F,4240` | 5⁶2⁶ | m |
|      1,024² | `10,0000` | 2²⁰ | M |
|         10⁹ | `3B9A,CA00` | 5⁹2⁹ | g |
|      1,024³ | `4000,0000` | 2³⁰ | G |
|        10¹² | `E8,D4A5,1000` | 5¹²2¹² | t |
|      1,024⁴ | `100,0000,0000` | 2⁴⁰ | T |
|        10¹⁵ | `3,8D7E,A4C6,8000` | 5¹⁵2¹⁵ | p |
|      1,024⁵ | `4,0000,0000,0000` | 2⁵⁰ | P |
|        10¹⁸ | `DE0,B6B3,A764,0000` | 5¹⁸2¹⁸ | x |
|      1,024⁶ | `1000,0000,0000,0000` | 2⁶⁰ | X |
|        10²¹ | ??? | 5²¹2²¹ | z |
|      1,024⁷ | `40,0000,0000,0000,0000` | 2⁷⁰ | Z |
|        10²⁴ | ??? | 5²⁴2²⁴ | y |
|      1,024⁸ | `1,0000,0000,0000,0000,0000` | 2⁸⁰ | Y |

##### 6.5.3.2  Rational numbers without natural numbers #####

| Decimal number | ComPriFacNot [basic number][#BASIC_NUMBERS] | ComPriFacNot [extended number][#EXTENDED_NUMBERS] | Remarks |
|------------:|------------------|-----------|---|
|         1/2 |  1/2 | 1/2 |
|       3 1/2 |  3+1/2 | 3+1/2 |
|        -1/2 |  -1/2 | -1/2 |
|       5 1/4 |  5+1/2² | 5+1/4 |
|      -5 1/4 |  -(5+1/2²) | -(5+1/4) |

##### 6.5.3.3  Mathematical constant π #####

> __ALL STATEMENTS WITHOUT GUARANTEE!!!__

| Decimal number | ComPriFacNot [basic number][#BASIC_NUMBERS] | ComPriFacNot [extended number][#EXTENDED_NUMBERS] | Remarks |
|------------:|-----------------|-----------|---|
|           3 | 3 | 3 | Mathematical constant π without decimal place |
|         3,1 | 3+1/52 | 3+1/A | Mathematical constant π with 1 decimal place |
|        3,14 | 3+7/5²2 | 3+7/Ⅼ | Mathematical constant π with 2 decimal places |
|        22/7 | B2/7 | B2/7 | Mathematical constant π p₁/q₁ ≈ 3,14285... |
|     333/106 | (#37)3²/(#53)2 | (#37)9/(#53)2 | Mathematical constant π p₂/q₂ ≈ 3,1415094... |
|     355/113 | (#71)5/(#113) | (#71)5/(#113) | Mathematical constant π p₃/q₃ ≈ 3,141592920... |
| 103,993/33,102 | (#103_993)/(#613)3³2 | (#103_993)/(#613)92 | Mathematical constant π p₄/q₄ ≈ 3,141592653011... |
| 104,348/33,215 | (#1_373)(#19)2²/(#73)D75 | (#1_373)(#19)4/(#73)D75 | Mathematical constant ππ p₅/q₅ ≈ 3,141592653921... |
| 4,272,943/1,360,120 | (#4_272_943)/(#919)(#37)52³ | (#4_272_943)/(#919)(#37)85 | Mathematical constant π p₁₀/q₁₀ ≈ 3,141592653589389... |
| 21,053,343,141/6,701,487,259 | (#14_007_547)(#167)3²/(#14_887)(#4_457)(#101) | (#14_007_547)(#167)9/(#14_887)(#4_457)(#101) | Mathematical constant π p₂₀/q₂₀ ≈ 3,141592653589793238462381... |

## 7  ⎈ Navigation ##

[🔙 Back](Home)
