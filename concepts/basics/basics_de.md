# ComPriFacNot (Compact Prime Factor Notation): Grundlagen #

Language (Sprache): :de: **Deutsch**; [:uk: English](basics_en)

Autor(en): Siehe [Git-Historie](basics_de/_history)  
Version: 3.0, 2021-12-09  
Seit: 1.0, 2021-11-26

<!-- Maximale Zeilenbreite/Print margin: 100 (Ausnahme: Zeilen mit Tabellen)                     -->

<!-- IDs für Links; vereinfacht das Warten dieser Seite in unterschiedlichen Sprachen -->
<!-- Interne Links, sortiert nach Gliederungsnummer -->
[#TOC]: #0--seiteninhalt
[#INTRO]: #1--einführung
[#INTRO_EXAMPLES]: #11--beispiele
[#INTRO_EXAMPLES_JAVA]: #111--java
[#INTRO_EXAMPLES_JAVASCRIPT]: #112--javascript
[#INTRO_EXAMPLES_VISUAL_BASIC]: #113--visualbasic
[#DIGITS]: #2--ziffern
[#FIRST_PRIME_NUMBERS]: #21--erste-primzahlen
[#BASIC_DIGITS]: #22--grundziffern
[#ALIAS_DIGITS]: #23--aliasziffern
[#UNUSED_CHARS]: #24--nicht-verwendete-zeichen
[#BASES]: #3--basen
[#BASIC_BASES]: #31--grundbasen
[#EXTENDED_BASES]: #32--erweiterte-basen
[#EXPONENTS]: #4--exponenten
[#DEFAULT_NOTATION]: #41--standardnotation
[#ALTERNATE_NOTATION]: #42--alternativnotation
[#ALTERNATE_NOTATION_EXAMPLE]: #421--beispiel
[#COMPONENTS]: #5--komponenten
[#BASIC_COMPONENTS]: #51--grundkomponenten
[#EXTENDED_COMPONENTS]: #52--erweiterte-komponenten
[#NUMBERS]: #6--zahlen
[#NATURAL_NUMBERS]: #61--natürliche-zahlen
[#SIGN]: #62--vorzeichen
[#INTEGERS]: #63--ganze-zahlen
[#RATIONAL_NUMBERS]: #64--rationale-zahlen
[#SHAM_FRACTIONS]: #641--scheinbrüche
[#PROPER_FRACTIONS]: #642--echte-brüche
[#MIXED_NUMBERS]: #643--gemischte-brüche
[#MIXED_NUMBERS_MATHS_NOTATION]: #644--mahematische-schreibweise
[#POSITIVE_FRACTIONS]: #645--positive-bruchzahlen
[#NEGATIVE_FRACTIONS]: #646--negative-bruchzahlen
[#NUMBER_NOTATIONS]: #65--darstellungsformen
[#BASIC_NUMBERS]: #651--grundzahlen
[#EXTENDED_NUMBERS]: #652--erweiterte-zahlen
[#NUMBERS_EXAMPLES]: #653--beispiele
[#NUMBERS_EXAMPLES_INTEGERS]: #6531--natürliche-zahlen-einschl-0
[#NUMBERS_EXAMPLES_FRACTIONS]: #6532--rationale-zahlen-ohne-natürliche-zahlen
[#NUMBERS_EXAMPLES_PI]: #6533--kreiszahl-π
[#NAVIGATION]: #7---navigation
<!-- Externe Links, sortiert nach ID -->
[BASE62]: https://de.wikipedia.org/wiki/Base62
[BASE64]: https://de.wikipedia.org/wiki/Base64
[COMMUTATIVE_PROPERTY]: https://de.wikipedia.org/wiki/Kommutativgesetz
[DECIMAL_DIGITS]: https://de.wikipedia.org/wiki/Dezimalsystem#Ziffern
[EBCDIC_500]: https://de.wikipedia.org/wiki/Extended_Binary_Coded_Decimal_Interchange_Code#EBCDIC_500
[EBCDIC_DF.03-DRV]: https://de.wikipedia.org/wiki/Extended_Binary_Coded_Decimal_Interchange_Code#EBCDIC-Variante_EBCDIC.DF.03-DRV_(CCSN:EDF03DRV)
[E_MATHEMATICAL_CONSTANT]: https://de.wikipedia.org/wiki/Eulersche_Zahl
[HEXADECIMAL_DIGITS]: https://de.wikipedia.org/wiki/Hexadezimalsystem
[INTEGER]: https://de.wikipedia.org/wiki/Ganze_Zahl
[LATIN_DIGITS]: https://de.wikipedia.org/wiki/R%C3%B6mische_Zahlschrift
[NATURAL_NUMBERS]: https://de.wikipedia.org/wiki/Nat%C3%BCrliche_Zahl
[PLAIN_TEXT]: https://de.wikipedia.org/wiki/Plain_text
[PRECEDENCE]: https://de.wikipedia.org/wiki/Operatorrangfolge
[RATIONAL_NUMBERS]: https://de.wikipedia.org/wiki/Rationale_Zahl
[SI_PREFIXES]: https://de.wikipedia.org/wiki/Vors%C3%A4tze_f%C3%BCr_Ma%C3%9Feinheiten
[SIGN_VALUE_NOTATION]: https://de.wikipedia.org/wiki/Additionssystem
[UNICODE]: https://unicode.org/

## 0  Seiteninhalt ##

<!-- Nachfolgendes Seiteninhaltsverzeichnis wird automatisch generiert und aktualisiert durch den
Visual Studio Code Editor, keine manuellen Eingriffe vornehmen!!! -->

- [ComPriFacNot (Compact Prime Factor Notation): Grundlagen](#comprifacnot-compact-prime-factor-notation-grundlagen)
  - [0  Seiteninhalt](#0--seiteninhalt)
  - [1  Einführung](#1--einführung)
    - [1.1  Beispiele](#11--beispiele)
      - [1.1.1  Java](#111--java)
      - [1.1.2  JavaScript](#112--javascript)
      - [1.1.3  VisualBasic](#113--visualbasic)
  - [2  Ziffern](#2--ziffern)
    - [2.1  Erste Primzahlen](#21--erste-primzahlen)
    - [2.2  Grundziffern](#22--grundziffern)
    - [2.3  Aliasziffern](#23--aliasziffern)
    - [2.4  Nicht verwendete Zeichen](#24--nicht-verwendete-zeichen)
  - [3  Basen](#3--basen)
    - [3.1  Grundbasen](#31--grundbasen)
    - [3.2  Erweiterte Basen](#32--erweiterte-basen)
  - [4  Exponenten](#4--exponenten)
    - [4.1  Standardnotation](#41--standardnotation)
    - [4.2  Alternativnotation](#42--alternativnotation)
      - [4.2.1  Beispiel](#421--beispiel)
  - [5  Komponenten](#5--komponenten)
    - [5.1  Grundkomponenten](#51--grundkomponenten)
    - [5.2  Erweiterte Komponenten](#52--erweiterte-komponenten)
  - [6  Zahlen](#6--zahlen)
    - [6.1  Natürliche Zahlen](#61--natürliche-zahlen)
    - [6.2  Vorzeichen](#62--vorzeichen)
    - [6.3  Ganze Zahlen](#63--ganze-zahlen)
    - [6.4  Rationale Zahlen](#64--rationale-zahlen)
      - [6.4.1  Scheinbrüche](#641--scheinbrüche)
      - [6.4.2  Echte Brüche](#642--echte-brüche)
      - [6.4.3  Gemischte Brüche](#643--gemischte-brüche)
      - [6.4.4  Mahematische Schreibweise](#644--mahematische-schreibweise)
      - [6.4.5  Positive Bruchzahlen](#645--positive-bruchzahlen)
      - [6.4.6  Negative Bruchzahlen](#646--negative-bruchzahlen)
    - [6.5  Darstellungsformen](#65--darstellungsformen)
      - [6.5.1  Grundzahlen](#651--grundzahlen)
      - [6.5.2  Erweiterte Zahlen](#652--erweiterte-zahlen)
      - [6.5.3  Beispiele](#653--beispiele)
        - [6.5.3.1  Natürliche Zahlen einschl. 0](#6531--natürliche-zahlen-einschl-0)
        - [6.5.3.2  Rationale Zahlen ohne Natürliche Zahlen](#6532--rationale-zahlen-ohne-natürliche-zahlen)
        - [6.5.3.3  Kreiszahl π](#6533--kreiszahl-π)
  - [7  ⎈ Navigation](#7---navigation)
<!-- TOC Ende -->

## 1  Einführung ##

ComPriFacNot (Compact Prime Factor Notation) ist ein Ansatz, die Primfaktoren einer
[rationalen Zahl][#RATIONAL_NUMBERS] möglichst kompakt darzustellen.

Die Darstellung einer [rationalen Zahl][#RATIONAL_NUMBERS] in Primfaktoren ist einerseits zwar
"Mathematischer Zucker", erschwert jedoch beim Lesen der Zahl, beim Aussprechen der Zahl und beim
Kommunizieren der Zahl an andere Systeme.

Daher wurde ein Ansatz entwickelt, der die Primfaktoren so darstellt, dass sie noch gut lesbar sind,
andererseits aber auch gut an andere Systeme weitergegeben werden können.

Die ComPriFacNot-Zahlen bestehen aus [Komponenten][#COMPONENTS], die ihrerseits aus [Basen][#BASES]
bestehen, die wiederum ihrerseits jeweils aus  [Ziffern][#DIGITS] und ggf. [Exponenten][#EXPONENTS]
bestehen.

Alle Elemente verwenden ausschließlich unformatierte Unicode-Zeichen ([Plain text][PLAIN_TEXT]), so
dass

- die Darstellung ohne HTML-Auszeichnungen möglich und
- eine Wertzuweisung in einem Computerprogramm zu einem Datenfeld in nur einer einzigen Code-Zeile
  möglich ist.

### 1.1  Beispiele ###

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

## 2  Ziffern ##

Es gibt zweit Arten von Ziffern:

- [Grundziffern][#BASIC_DIGITS] und
- [Aliasziffern][#ALIAS_DIGITS]

Bei den auf Buchstaben basierenden ComPriFacNot-Ziffern wird sehrwohl zwischen Groß- und
Kleinbuchstaben unterschieden, und in einigen Fällen werden auch diakritische Zeichen verwendet
(z. B. "Ā"), so dass aus unterschiedlichen Inspirationsquellen eine möglichst große
Vereinigungsmenge gebildet werden konnte.

Die Ziffern sind in folgender Reihenfolge von anderen Systemen inspiriert:

1. [Dezimalziffern][DECIMAL_DIGITS]
2. [Hexadezimalziffern][HEXADECIMAL_DIGITS]
3. [SI-Präfixe][SI_PREFIXES]:
   1. Binäre (KiBi, MeBi, GiBi, TeBi, PeBi, ExBi, ZeBi und YoBi) mit Großbuchstaben
   2. Dezimale (Kilo, Mega, Giga, Tera, Peta, Exa, Zetta und Yotta) mit Kleinbuchstaben
4. [Base64][BASE64]
5. [Base62][BASE62]
6. [Römischen Ziffern][LATIN_DIGITS]
7. [Unicode][UNICODE] (mal als Dezimal-, mal als Hexadezimalcode)
8. [EBCDIC 500][EBCDIC_500] (mal als Hexadezimal-, mal als Oktalzahlcode)
9. [EBCDIC-Variante EBCDIC.DF.03-DRV (CCSN:EDF03DRV)][EBCDIC_DF.03-DRV]

### 2.1  Erste Primzahlen ###

Nachfolgend die ersten 200 Primzahlen im Dezimalsystem (unformatiert).

> __ALLE ANGABEN OHNE GEWÄHR!!!__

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

### 2.2  Grundziffern ###

Grundziffern sind 0 und 1 sowie ausschließlich die [ersten 100 Primzahlen][#FIRST_PRIME_NUMBERS]
von 2 einschl. bis 541 (dezimal) einschl.

Es werden folgende Grundziffern verwendet (sortiert aufsteigend nach Dezimalwert):

| Primzahl-Index (dezimal) | ComPriFacNot-Grundziffer | Unicode#          | Wert als Dezimalzahl | Wert als Hexadezimalzahl | Wert als Oktalzahl | Ursprung/​Inspirationsquelle                                                 |
|-------------------------:|:------------------------:|-------------------|---------------------:|-------------------------:|-------------------:|-----------------------------------------------------------------------------|
|                      ./. | `0` (0)                  | U+0030 (48)       | **0**                | 0                        | 0                  | Ziffer 0 im [Dezimalsystem][DECIMAL_DIGITS]                                 |
|                      ./. | `1` (1)                  | U+0031 (49)       | **1**                | 1                        | 1                  | Ziffer 1 im [Dezimalsystem][DECIMAL_DIGITS]                                 |
|                        1 | `2` (2)                  | U+0032 (50)       | **2**                | 2                        | 2                  | Ziffer 2 im [Dezimalsystem][DECIMAL_DIGITS]                                 |
|                        2 | `3` (3)                  | U+0033 (51)       | **3**                | 3                        | 3                  | Ziffer 3 im [Dezimalsystem][DECIMAL_DIGITS]                                 |
|                        3 | `5` (5)                  | U+0035 (53)       | **5**                | 5                        | 5                  | Ziffer 5 im [Dezimalsystem][DECIMAL_DIGITS]                                 |
|                        4 | `7` (7)                  | U+0037 (54)       | **7**                | 7                        | 7                  | Ziffer 7 im [Dezimalsystem][DECIMAL_DIGITS]                                 |
|                        5 | `B` (B)                  | U+0042 (66)       | 11                   | **B**                    | 13                 | Ziffer B im [Hexadezimalsystem][HEXADECIMAL_DIGITS]                         |
|                        6 | `D` (D)                  | U+0044 (68)       | 13                   | **D**                    | 15                 | Ziffer D im [Hexadezimalsystem][HEXADECIMAL_DIGITS]                         |
|                        7 | `H` (H)                  | U+0048 (72)       | **17**               | 11                       | 21                 | Zeichen H in [Base62][BASE62] Code **17** (dezimal)                         |
|                        8 | `J` (J)                  | U+004A (74)       | **19**               | 13                       | 23                 | Zeichen J in [Base62][BASE62] Code **19** (dezimal)                         |
|                        9 | `N` (N)                  | U+004E (78)       | **23**               | 17                       | 27                 | Zeichen N in [Base62][BASE62] Code **23** (dezimal)                         |
|                       10 | `d` (d)                  | U+0064 (100)      | **29**               | 1D                       | 35                 | Zeichen d in [Base64][BASE64] Code **29** (dezimal)                         |
|                       11 | `V` (V)                  | U+0076 (118)      | **31**               | 1F                       | 37                 | Zeichen V in [Base62][BASE62] Code **31** (dezimal)                         |
|                       12 | `b` (b)                  | U+0062 (98)       | **37**               | 25                       | 45                 | Zeichen b in [Base62][BASE62] Code **37** (dezimal)                         |
|                       13 | `f` (f)                  | U+0066 (102)      | **41**               | 29                       | 51                 | Zeichen f in [Base62][BASE62] Code **41** (dezimal)                         |
|                       14 | `r` (r)                  | U+0072 (114)      | **43**               | 2B                       | 53                 | Zeichen r in [Base64][BASE64] Code **43** (dezimal)                         |
|                       15 | `l` (l)                  | U+006C (108)      | **47**               | 2F                       | 57                 | Zeichen l in [Base62][BASE62] Code **47** (dezimal)                         |
|                       16 | `S` (S)                  | U+00**53** (83)   | **53**               | 35                       | 65                 | Zeichen S im [Unicode][UNICODE] Code **53** (hexadezimal)                   |
|                       17 | `ß` (ß)                  | U+00DF (223)      | **59**               | 3B                       | 73                 | Zeichen ß im [EBCDIC 500][EBCDIC_500] Code **59** (hexadezimal)             |
|                       18 | `a` (a)                  | U+00**61** (97)   | **61**               | 3D                       | 75                 | Zeichen a im [Unicode][UNICODE] Code **61** (hexadezimal)                   |
|                       19 | `ä` (ä)                  | U+00E4 (228)      | 67                   | **43**                   | 103                | Zeichen ä im [EBCDIC 500][EBCDIC_500] Code **43** (hexadezimal)             |
|                       20 | `q` (q)                  | U+00**71** (113)  | **71**               | 47                       | 107                | Zeichen q im [Unicode][UNICODE] Code **71** (hexadezimal)                   |
|                       21 | `s` (s)                  | U+00**73** (115)  | **73**               | 49                       | 111                | Zeichen s im [Unicode][UNICODE] Code **73** (hexadezimal)                   |
|                       22 | `ö` (ö)                  | U+00F6 (246)      | 79                   | **4F**                   | 117                | Zeichen ö im [EBCDIC.DF.03-DRV][EBCDIC_DF.03-DRV] Code **4F** (hexadezimal) |
|                       23 | `ë` (ë)                  | U+00EB (235)      | 83                   | **53**                   | 123                | Zeichen ë im [EBCDIC 500][EBCDIC_500] Code **53** (hexadezimal)             |
|                       24 | `i` (i)                  | U+0069 (105)      | **89**               | 59                       | 131                | Zeichen i im [EBCDIC 500][EBCDIC_500] Code **89** (hexadezimal)             |
|                       25 | `ý` (ý)                  | U+00FD (253)      | 97                   | 61                       | **141**            | Zeichen ý im [EBCDIC 500][EBCDIC_500] Code **141** (dezimal)                |
|                       26 | `ā` (ā)                  | U+0**101** (257)  | **101**              | 65                       | 145                | Zeichen ā im [Unicode][UNICODE] Code **101** (hexadezimal)                  |
|                       27 | `ă` (ă)                  | U+0**103** (259)  | **103**              | 67                       | 147                | Zeichen ă im [Unicode][UNICODE] Code **103** (hexadezimal)                  |
|                       28 | `ć` (ć)                  | U+0**107** (263)  | **107**              | 6B                       | 153                | Zeichen ć im [Unicode][UNICODE] Code **107** (hexadezimal)                  |
|                       29 | `ĉ` (ĉ)                  | U+0**109** (265)  | **109**              | 6D                       | 155                | Zeichen ĉ im [Unicode][UNICODE] Code **109** (hexadezimal)                  |
|                       30 | `ē` (ē)                  | U+0**113** (275)  | **113**              | 71                       | 161                | Zeichen ē im [Unicode][UNICODE] Code **113** (hexadezimal)                  |
|                       31 | `ħ` (ħ)                  | U+0**127** (295)  | **127**              | 7F                       | 177                | Zeichen ħ im [Unicode][UNICODE] Code **127** (hexadezimal)                  |
|                       32 | `c` (c)                  | U+0063 (99)       | 131                  | **83**                   | 203                | Zeichen c im [EBCDIC 500][EBCDIC_500] Code **83** (hexadezimal)             |
|                       33 | `ķ` (ķ)                  | U+0**137** (311)  | **137**              | 89                       | 211                | Zeichen ķ im [Unicode][UNICODE] Code **137** (hexadezimal)                  |
|                       34 | `Ĺ` (Ĺ)                  | U+0**139** (313)  | **139**              | 8B                       | 213                | Zeichen Ĺ im [Unicode][UNICODE] Code **139** (hexadezimal)                  |
|                       35 | `n` (n)                  | U+006E (110)      | 149                  | **95**                   | 225                | Zeichen n im [EBCDIC 500][EBCDIC_500] Code **95** (hexadezimal)             |
|                       36 | `ő` (ő)                  | U+0**151** (337)  | **151**              | 97                       | 227                | Zeichen ő im [Unicode][UNICODE] Code **151** (hexadezimal)                  |
|                       37 | `ŗ` (ŗ)                  | U+0**157** (343)  | **157**              | 9D                       | 235                | Zeichen ŗ im [Unicode][UNICODE] Code **157** (hexadezimal)                  |
|                       38 | `ţ` (ţ)                  | U+0**163** (355)  | **163**              | A3                       | 243                | Zeichen ţ im [Unicode][UNICODE] Code **163** (hexadezimal)                  |
|                       39 | `ŧ` (ŧ)                  | U+0**167** (359)  | **167**              | A7                       | 247                | Zeichen ŧ im [Unicode][UNICODE] Code **167** (hexadezimal)                  |
|                       40 | `Ý` (Ý)                  | U+00DD (221)      | 173                  | **AD**                   | 255                | Zeichen Ý im [EBCDIC 500][EBCDIC_500] Code **AD** (hexadezimal)             |
|                       41 | `Ź` (Ź)                  | U+0**179** (377)  | **179**              | B3                       | 263                | Zeichen Ź im [Unicode][UNICODE] Code **179** (hexadezimal)                  |
|                       42 | `Ɓ` (Ɓ)                  | U+0**181** (385)  | **181**              | B5                       | 265                | Zeichen Ɓ im [Unicode][UNICODE] Code **181** (hexadezimal)                  |
|                       43 | `Ƒ` (Ƒ)                  | U+0**191** (401)  | **191**              | BF                       | 277                | Zeichen Ƒ im [Unicode][UNICODE] Code **191** (hexadezimal)                  |
|                       44 | `Á` (Á)                  | U+00C1 (**193**)  | **193**              | C1                       | 301                | Zeichen Á im [Unicode][UNICODE] Code **193** (dezimal)                      |
|                       45 | `Å` (Å)                  | U+00C5 (**197**)  | **197**              | C5                       | 305                | Zeichen Å im [Unicode][UNICODE] Code **197** (dezimal)                      |
|                       46 | `Ç` (Ç)                  | U+00C7 (**199**)  | **199**              | C7                       | 307                | Zeichen Ç im [Unicode][UNICODE] Code **199** (dezimal)                      |
|                       47 | `Ó` (Ó)                  | U+00D3 (**211**)  | **211**              | D3                       | 323                | Zeichen Ó im [Unicode][UNICODE] Code **211** (dezimal)                      |
|                       48 | `ÿ` (ÿ)                  | U+00FF (255)      | 223                  | **DF**                   | 337                | Zeichen ÿ im [EBCDIC 500][EBCDIC_500] Code **DF** (hexadezimal)             |
|                       49 | `ã` (ã)                  | U+00E3 (**227**)  | **227**              | E3                       | 343                | Zeichen ã im [Unicode][UNICODE] Code **227** (dezimal)                      |
|                       50 | `å` (å)                  | U+00E5 (**229**)  | **229**              | E5                       | 345                | Zeichen å im [Unicode][UNICODE] Code **229** (dezimal)                      |
|                       51 | `é` (é)                  | U+00E9 (**233**)  | **233**              | E9                       | 351                | Zeichen é im [Unicode][UNICODE] Code **233** (dezimal)                      |
|                       52 | `ï` (ï)                  | U+00EF (**239**)  | **239**              | EF                       | 357                | Zeichen ï im [Unicode][UNICODE] Code **239** (dezimal)                      |
|                       53 | `ñ` (ñ)                  | U+00F1 (**241**)  | **241**              | F1                       | 361                | Zeichen ñ im [Unicode][UNICODE] Code **241** (dezimal)                      |
|                       54 | `û` (û)                  | U+00FB (**251**)  | **251**              | FB                       | 373                | Zeichen û im [Unicode][UNICODE] Code **251** (dezimal)                      |
|                       55 | `ɗ` (ɗ)                  | U+0**257** (599)  | **257**              | 101                      | 401                | Zeichen ɗ im [Unicode][UNICODE] Code **257** (hexadezimal)                  |
|                       56 | `ɣ` (ɣ)                  | U+0**263** (611)  | **263**              | 107                      | 407                | Zeichen ɣ im [Unicode][UNICODE] Code **263** (hexadezimal)                  |
|                       57 | `č` (č)                  | U+010D (**269**)  | **269**              | 10D                      | 415                | Zeichen č im [Unicode][UNICODE] Code **269** (dezimal)                      |
|                       58 | `ɱ` (ɱ)                  | U+0**271** (625)  | **271**              | 10F                      | 417                | Zeichen ɱ im [Unicode][UNICODE] Code **271** (hexadezimal)                  |
|                       59 | `ĕ` (ĕ)                  | U+0115 (**277**)  | **277**              | 115                      | 425                | Zeichen ĕ im [Unicode][UNICODE] Code **277** (dezimal)                      |
|                       60 | `ę` (ę)                  | U+0119 (**281**)  | **281**              | 119                      | 431                | Zeichen ę im [Unicode][UNICODE] Code **281** (dezimal)                      |
|                       61 | `ě` (ě)                  | U+011B (**283**)  | **283**              | 11B                      | 433                | Zeichen ě im [Unicode][UNICODE] Code **283** (dezimal)                      |
|                       62 | `ĥ` (ĥ)                  | U+0125 (**293**)  | **293**              | 125                      | 445                | Zeichen ĥ im [Unicode][UNICODE] Code **293** (dezimal)                      |
|                       63 | `Ǐ` (Ǐ)                  | U+01CF (**463**)  | 307                  | 133                      | **463**            | Zeichen Ǐ im [Unicode][UNICODE] Code **463** (dezimal)                      |
|                       64 | `Ǔ` (Ǔ)                  | U+01D3 (**467**)  | 311                  | 137                      | **467**            | Zeichen Ǔ im [Unicode][UNICODE] Code **467** (dezimal)                      |
|                       65 | `Ǘ` (Ǘ)                  | U+01D7 (**471**)  | 313                  | 139                      | **471**            | Zeichen Ǘ im [Unicode][UNICODE] Code **471** (dezimal)                      |
|                       66 | `Ǜ` (Ǜ)                  | U+01DB (**475**)  | 317                  | 13D                      | **475**            | Zeichen Ǜ im [Unicode][UNICODE] Code **475** (dezimal)                      |
|                       67 | `ŋ` (ŋ)                  | U+014B (**331**)  | **331**              | 14B                      | 513                | Zeichen ŋ im [Unicode][UNICODE] Code **331** (dezimal)                      |
|                       68 | `ȉ` (ȉ)                  | U+0209 (**521**)  | 337                  | 151                      | **521**            | Zeichen ȉ im [Unicode][UNICODE] Code **521** (dezimal)                      |
|                       69 | `ś` (ś)                  | U+015B (**347**)  | **347**              | 15B                      | 533                | Zeichen ś im [Unicode][UNICODE] Code **347** (dezimal)                      |
|                       70 | `ŝ` (ŝ)                  | U+015D (**349**)  | **349**              | 15D                      | 535                | Zeichen ŝ im [Unicode][UNICODE] Code **349** (dezimal)                      |
|                       71 | `š` (š)                  | U+0161 (**353**)  | **353**              | 161                      | 541                | Zeichen š im [Unicode][UNICODE] Code **353** (dezimal)                      |
|                       72 | `ȣ` (ȣ)                  | U+0223 (**547**)  | 359                  | 167                      | **547**            | Zeichen ȣ im [Unicode][UNICODE] Code **547** (dezimal)                      |
|                       73 | `ů` (ů)                  | U+016F (**367**)  | **367**              | 16F                      | 557                | Zeichen ů im [Unicode][UNICODE] Code **367** (dezimal)                      |
|                       74 | `ŵ` (ŵ)                  | U+0175 (**373**)  | **373**              | 175                      | 565                | Zeichen ŵ im [Unicode][UNICODE] Code **373** (dezimal)                      |
|                       75 | `Ż` (Ż)                  | U+017B (**379**)  | **379**              | 17B                      | 573                | Zeichen Ż im [Unicode][UNICODE] Code **379** (dezimal)                      |
|                       76 | `ſ` (ſ)                  | U+017F (**383**)  | **383**              | 17F                      | 577                | Zeichen ſ im [Unicode][UNICODE] Code **383** (dezimal)                      |
|                       77 | `ƅ` (ƅ)                  | U+0185 (**389**)  | **389**              | 185                      | 605                | Zeichen ƅ im [Unicode][UNICODE] Code **389** (dezimal)                      |
|                       78 | `ƍ` (ƍ)                  | U+018D (**397**)  | **397**              | 18D                      | 615                | Zeichen ƍ im [Unicode][UNICODE] Code **397** (dezimal)                      |
|                       79 | `Ё` (Ё)                  | U+0**401** (1025) | **401**              | 191                      | 621                | Zeichen Ё im [Unicode][UNICODE] Code **401** (hexadezimal)                  |
|                       80 | `ƙ` (ƙ)                  | U+0199 (**409**)  | **409**              | 199                      | 631                | Zeichen ƙ im [Unicode][UNICODE] Code **409** (dezimal)                      |
|                       81 | `ƣ` (ƣ)                  | U+01A3 (**419**)  | **419**              | 1A3                      | 643                | Zeichen ƣ im [Unicode][UNICODE] Code **419** (dezimal)                      |
|                       82 | `ƥ` (ƥ)                  | U+01A5 (**421**)  | **421**              | 1A5                      | 645                | Zeichen ƥ im [Unicode][UNICODE] Code **421** (dezimal)                      |
|                       83 | `ʑ` (ʑ)                  | U+0291 (**657**)  | 431                  | 1AF                      | **657**            | Zeichen ʑ im [Unicode][UNICODE] Code **657** (dezimal)                      |
|                       84 | `Ʊ` (Ʊ)                  | U+01B1 (**433**)  | **433**              | 1B1                      | 661                | Zeichen Ʊ im [Unicode][UNICODE] Code **433** (dezimal)                      |
|                       85 | `й` (й)                  | U+0**439** (1081) | **439**              | 1B7                      | 667                | Zeichen й im [Unicode][UNICODE] Code **439** (hexadezimal)                  |
|                       86 | `ƻ` (ƻ)                  | U+01BB (**443**)  | **443**              | 1BB                      | 673                | Zeichen ƻ im [Unicode][UNICODE] Code **443** (dezimal)                      |
|                       87 | `щ` (щ)                  | U+0**449** (1097) | **449**              | 1C1                      | 701                | Zeichen щ im [Unicode][UNICODE] Code **449** (hexadezimal)                  |
|                       88 | `ˇ` (ˇ)                  | U+02C7 (**711**)  | 457                  | 1C9                      | **711**            | Zeichen ˇ im [Unicode][UNICODE] Code **711** (dezimal)                      |
|                       89 | `Ǎ` (Ǎ)                  | U+01CD (**461**)  | **461**              | 1CD                      | 715                | Zeichen Ǎ im [Unicode][UNICODE] Code **461** (dezimal)                      |
|                       90 | `ѣ` (ѣ)                  | U+0**463** (1123) | **463**              | 1CF                      | 717                | Zeichen ѣ im [Unicode][UNICODE] Code **463** (hexadezimal)                  |
|                       91 | `ѧ` (ѧ)                  | U+0**467** (1127) | **467**              | 1D3                      | 723                | Zeichen ѧ im [Unicode][UNICODE] Code **467** (hexadezimal)                  |
|                       92 | `ǟ` (ǟ)                  | U+01DF (**479**)  | **479**              | 1DF                      | 737                | Zeichen ǟ im [Unicode][UNICODE] Code **479** (dezimal)                      |
|                       93 | `ǧ` (ǧ)                  | U+01E7 (**487**)  | **487**              | 1E7                      | 747                | Zeichen ǧ im [Unicode][UNICODE] Code **487** (dezimal)                      |
|                       94 | `ǫ` (ǫ)                  | U+01EB (**491**)  | **491**              | 1EB                      | 753                | Zeichen ǫ im [Unicode][UNICODE] Code **491** (dezimal)                      |
|                       95 | `ҙ` (ҙ)                  | U+0**499** (1177) | **499**              | 1F3                      | 763                | Zeichen ҙ im [Unicode][UNICODE] Code **499** (hexadezimal)                  |
|                       96 | `Ƿ` (Ƿ)                  | U+01F7 (**503**)  | **503**              | 1F7                      | 767                | Zeichen Ƿ im [Unicode][UNICODE] Code **503** (dezimal)                      |
|                       97 | `ǽ` (ǽ)                  | U+01FD (**509**)  | **509**              | 1FD                      | 775                | Zeichen ǽ im [Unicode][UNICODE] Code **509** (dezimal)                      |
|                       98 | `ԡ` (ԡ)                  | U+0**521** (1313) | **521**              | 209                      | 1011               | Zeichen ԡ im [Unicode][UNICODE] Code **521** (hexadezimal)                  |
|                       99 | `ȋ` (ȋ)                  | U+020B (**523**)  | **523**              | 20B                      | 1013               | Zeichen ȋ im [Unicode][UNICODE] Code **523** (dezimal)                      |
|                      100 | `Ћ` (Ћ)                  | U+040B (**1035**) | 541                  | 21D                      | **1035**           | Zeichen Ћ im [Unicode][UNICODE] Code **1.035** (dezimal)                    |

### 2.3  Aliasziffern ###

Aliasziffern sind Abkürzungen von ComPriFacNot-[Grundzahlen][#BASIC_NUMBERS] und können ihrerseits
als Ziffern von [Erweiterten Basen][#EXTENDED_BASES] verwendet werden.

Die Zuordnung von [Aliasziffern][#ALIAS_DIGITS] zu [Grundzahlen][#BASIC_NUMBERS] ist ein-eindeutig,
d. h. es gibt keine zwei oder mehr verschiedene Aliasziffern zu derselben
[Grundzahl][#BASIC_NUMBERS].

Es ist aber möglich, daß ein- und dieselbe [Grundzahl][#BASIC_NUMBERS], die keiner
[Aliasziffer][#ALIAS_DIGITS] zugeordnet ist, durch verschiedene
[Erweiterten Zahlen][#EXTENDED_NUMBERS] mit unterschiedlichen Kombinationen aus
[Aliasziffern][#ALIAS_DIGITS] und [Grund-][#BASIC_DIGITS] substituiert werden kann: Die Dezimalzahl
20 hat die ComPriFacNot-[Grundzahl][#BASIC_NUMBERS] 52², und sowohl für 52 → A als auch für 2² → 4
gibt es jeweils eine [Aliasziffer][#ALIAS_DIGITS], so dass es zwei
[Erweiterte Zahlen][#EXTENDED_NUMBERS] gibt, nämlich A2 und 54.

Es wird empfohlen, beim Substituieren von [Grundzahlen][#BASIC_NUMBERS] durch
[Erweiterten Zahlen][#EXTENDED_NUMBERS] die Liste der Aliase in absteigender Reihenfolge - sortiert
nach dem Dezimalwert - abzuarbeiten, so daß immer dieselbe [Erweiterte Zahl][#EXTENDED_NUMBERS] bei
dem Substitutionslauf herauskommt, und es nicht dem Zufall überlassen bleibt, ob - um bei dem obigen
Beispiel zu bleiben - die ComPriFacNot-[Grundzahl][#BASIC_NUMBERS] 52² zur
[Erweiterten Zahl][#EXTENDED_NUMBERS] A2 oder in 54 substituiert wird.

Aliasziffern, sortiert nach

1. Dezimalziffern
2. Lateinische Buchstaben (zuerst lexikalisch, dann nach Unicode#, d. h. zuerst Großbuchstaben ohne
   diakritische Zeichen, dann Kleinbuchstaben ohne diakritische Zeichen, dann mit diakritischen
   Zeichen)
3. Sonderzeichen nach Unicode#

| Com­Pri­Fac­Not-Aliasziffer | Uni­code#      | Zugrunde­liegende Com­Pri­Fac­Not-[Grundzahl][#BASIC_NUMBERS] | Entsprechung im Dezimal­system | Entsprechung im Hexadezimalsystem | Ursprung                                    |
|:------------------------:|---------------|----------------------------------------------------------:|------------------------------:|----------------------------------:|---------------------------------------------|
| `4` (4)                  | U+0034 (52)   | 2²                                                        | 4                             | 4                                 | Ziffer 4 im Dezimalsystem                   |
| `6` (6)                  | U+0036 (54)   | 32                                                        | 6                             | 6                                 | Ziffer 6 im Dezimalsystem                   |
| `8` (8)                  | U+0038 (56)   | 2³                                                        | 8                             | 8                                 | Ziffer 8 im Dezimalsystem                   |
| `9` (9)                  | U+0039 (57)   | 3²                                                        | 9                             | 9                                 | Ziffer 9 im Dezimalsystem                   |
| `A` (A)                  | U+0041 (65)   | 52                                                        | 10                            | A                                 | Ziffer A im Hexadezimalsystem               |
| `Ā` (Ā)                  | U+0100 (256)  | 2⁸                                                        | 256                           | 100                               | Zeichen Ā für Unicode# 256 (dezimal)        |
| `Ȁ` (Ȁ)                  | U+0200 (512)  | 2⁹                                                        | 512                           | 200                               | Zeichen Ȁ für Unicode# 512 (dezimal)        |
| `C` (C)                  | U+0043 (67)   | 32²                                                       | 12                            | C                                 | Ziffer C im Hexadezimalsystem               |
| `E` (E)                  | U+0045 (69)   | 72                                                        | 14                            | E                                 | Ziffer E im Hexadezimalsystem               |
| `F` (F)                  | U+0046 (70)   | 53                                                        | 15                            | F                                 | Ziffer F im Hexadezimalsystem               |
| `G` (G)                  | U+0047 (71)   | 2³⁰                                                       | 1.024³                        | 4000.0000                         | SI-Präfix GiBi (Gi)                         |
| `g` (g)                  | U+0067 (103)  | 5⁹2⁹                                                      | 10⁹                           | 3B9A.CA00                         | SI-Präfix Giga (G)                          |
| `h` (h)                  | U+0068 (104)  | 5²2²                                                      | 100                           | 64                                | SI-Präfix Hekto                             |
| `K` (K)                  | U+004B (75)   | 2¹⁰                                                       | 1.024                         | 400                               | SI-Präfix Kibi (Ki)                         |
| `k` (k)                  | U+006B (107)  | 5³2³                                                      | 1.000                         | 3E8                               | SI-Präfix Kilo                              |
| `M` (M)                  | U+004D (77)   | 2²⁰                                                       | 1.024²                        | 10.0000                           | SI-Präfix MeBi (Mi)                         |
| `m` (m)                  | U+006D (109)  | 5⁶2⁶                                                      | 10⁶                           | F.4240                            | SI-Präfix Mega (M)                          |
| `P` (P)                  | U+0050 (80)   | 2⁵⁰                                                       | 1.024⁵                        | 4.000.000.0000                    | SI-Präfix PeBi (Pi)                         |
| `p` (p)                  | U+0070 (112)  | 5¹⁵2¹⁵                                                    | 10¹⁵                          | 3.8D7E.A4C6.8000                  | SI-Präfix Peta (P)                          |
| `Q` (Q)                  | U+0051 (81)   | 2⁴                                                        | 16                            | 10                                | Ziffer Q im Base64 für Code 16 (dezimal)    |
| `T` (T)                  | U+0054 (84)   | 2⁴⁰                                                       | 1.024⁴                        | 100.0000.0000                     | SI-Präfix TeBi (Ti)                         |
| `t` (t)                  | U+0074 (116)  | 5¹²2¹²                                                    | 10¹²                          | E8.D4A5.1000                      | SI-Präfix Tera (T)                          |
| `W` (W)                  | U+0057 (87)   | 2⁵                                                        | 32                            | 20                                | Zeichen W im Base62 für Code 32 (dezimal)   |
| `X` (X)                  | U+0058 (88)   | 2⁶⁰                                                       | 1.024⁶                        | 1000.0000.0000.0000               | SI-Präfix E***x***Bi (Ei)                   |
| `x` (x)                  | U+0078 (120)  | 5¹⁸2¹⁸                                                    | 10¹⁸                          | DE0.B6B3.A764.0000                | SI-Präfix E***x***a (E)                     |
| `Y` (Y)                  | U+0059 (89)   | 2⁸⁰                                                       | 1.024⁸                        | 1.0000.0000.0000.0000.0000        | SI-Präfix YoBi (Yi)                         |
| `y` (y)                  | U+0079 (121)  | 5²⁴2²⁴                                                    | 10²⁴                          | ???                               | SI-Präfix Yotta (Y)                         |
| `Z` (Z)                  | U+005A (90)   | 2⁷⁰                                                       | 1.024⁷                        | 40.0000.0000.0000.0000            | SI-Präfix ZeBi (Zi)                         |
| `z` (z)                  | U+007A (122)  | 5²¹2²¹                                                    | 10²¹                          | ???                               | SI-Präfix Zetta (Z)                         |
| `@` (@)                  | U+0040 (64)   | 2⁶                                                        | 64                            | 40                                | Zeichen @ für Unicode# 64 (dezimal)         |
| `Ø` (Ø)                  | U+00D8 (216)  | 2⁷                                                        | 128                           | 80                                | Zeichen Ø in EBCDIC 500 Code# 128 (dezimal) |
| `Ⅼ` (Ⅼ)                  | U+216C (8556) | 5²2                                                       | 50                            | 32                                | Römische Ziffer Ⅼ                           |
| `Ð` (Ð)                  | U+0110 (272)  | 5³2²                                                      | 500                           | 1F4                               | Römische Ziffer Ⅾ - Unicode U+216E (8558) -; zur Vermeidung von Verwechslungen mit der Basisziffer D - Unicode# U+0044 (68) - wird **nicht** Ⅾ - Unicode U+216E (8558) - verwendet! |
| `ↁ` (ↁ)                  | U+2181 (8577) | 5⁴2³                                                      | 5.000                         | 1388                              | Römische Ziffer ↁ                           |
| `ↂ` (ↂ)                | U+2182 (8578) | 5⁴2⁴                                                      | 10.000                         | 2710                              | Römische Ziffer ↂ                          |
| `ↇ` (ↇ)                  | U+2187 (8583) | 5⁵2⁴                                                     | 50.000                          | C350                              | Römische Ziffer ↇ                          |
| `ↈ` (ↈ)                | U+2188 (8584) | 5⁵2⁵                                                      | 100.000                        | 1.86A0                            | Römische Ziffer ↈ                          |

### 2.4  Nicht verwendete Zeichen ###

> __ALLE ANGABEN OHNE GEWÄHR!!!__

Folgende Zeichen werden in ComPriFacNot absichtlich gegenwärtig nicht für [Ziffern][#DIGITS] - weder
für [Grund-][#BASIC_DIGITS] noch [Aliasziffern][#ALIAS_DIGITS] - verwendet:

| Zeichen      | Uni­code#                    | Grund für Nichtverwendung                                                                                                                              |
|:------------:|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| `⁰` (⁰)      | U+2070 (8304)               | Verwendung als Dezimalziffer 0 im [Exponenten][#DEFAULT_NOTATION]                                                                                      |
| `¹` (¹)      | U+00B9 (185)                | Verwendung als Dezimalziffer 1 im [Exponenten][#DEFAULT_NOTATION]                                                                                      |
| `²` (²)      | U+00B2 (178)                | Verwendung als Dezimalziffer 2 im [Exponenten][#DEFAULT_NOTATION]                                                                                      |
| `³` (³)      | U+00B3 (179)                | Verwendung als Dezimalziffer 3 im [Exponenten][#DEFAULT_NOTATION]                                                                                      |
| `⁴` (⁴)      | U+2074 (8308)               | Verwendung als Dezimalziffer 4 im [Exponenten][#DEFAULT_NOTATION]                                                                                      |
| `⁵` (⁵)      | U+2075 (8309)               | Verwendung als Dezimalziffer 5 im [Exponenten][#DEFAULT_NOTATION]                                                                                      |
| `⁶` (⁶)      | U+2076 (8310)               | Verwendung als Dezimalziffer 6 im [Exponenten][#DEFAULT_NOTATION]                                                                                      |
| `⁷` (⁷)      | U+2077 (8311)               | Verwendung als Dezimalziffer 7 im [Exponenten][#DEFAULT_NOTATION]                                                                                      |
| `⁸` (⁸)      | U+2078 (8312)               | Verwendung als Dezimalziffer 8 im [Exponenten][#DEFAULT_NOTATION]                                                                                      |
| `⁹` (⁹)      | U+2079 (8313)               | Verwendung als Dezimalziffer 9 im [Exponenten][#DEFAULT_NOTATION]                                                                                      |
| `Ⅾ` (Ⅾ)     | U+216E (8558)               | Verwechslungsgefahr mit der [Grundziffer][#BASIC_DIGITS] D, Unicode# U+0044 (68)                                                                       |
| `ď` (ď)      | U+010F (271)                | Verwechslungsgefahr mit einer Kombination aus dem Zeichen d und einem Apostroph (´)                                                                    |
| `Ë` (Ë)      | U+00CB (203)                | Verwechslungsgefahr mit der [Grundziffer][#BASIC_DIGITS] Ё, Unicode# U+0401 (1025)                                                                     |
| `e` (e)      | U+0065 (101)                | Verwechslungsgefahr mit der [Eulerschen Zahl *e*][E_MATHEMATICAL_CONSTANT] (≈ 2,71828183...)                                                           |
| `ı` (ı)      | U+0131 (305)                | Verwechslungsgefahr mit den [Grundziffern][#BASIC_DIGITS] 1 und l - Unicode# U+006C (108) -                                                            |
| `ї` (ї)      | U+0457 (1111)               | Verwechslungsgefahr mit der [Grundziffern][#BASIC_DIGITS] ï - Unicode# U+00EF (239) -                                                                  |
| `ĳ` (ĳ)      | U+0133 (307)                | Verwechslungsgefahr mit einer Kombination aus der [Grundziffer][#BASIC_DIGITS] i - Unicode# U+0069 (105) - und dem Zeichen j - Unicode# U+006A (106) - |
| `L` (L)      | U+004C (76)                 | Verwechslungsgefahr mit der [Aliasziffer][#ALIAS_DIGITS] Ⅼ, Unicode# U+216C (8556)                                                                     |
| `Ľ` (Ľ)      | U+013D (317)                | Verwechslungsgefahr mit der [Grundziffer][#BASIC_DIGITS] Ĺ, Unicode# U+0139 (313)                                                                      |
| `ǉ` (ǉ)      | U+01C9 (457)                | Verwechslungsgefahr mit einer Kombination aus der [Grundziffer][#BASIC_DIGITS] l - Unicode# U+006C (108) - und dem Zeichen j - Unicode# U+006A (106) - |
| `ŉ` (ŉ)      | U+0149 (329)                | Verwechslungsgefahr mit einer Kombination aus einem Apostroph (´) und der [Grundziffer][#BASIC_DIGITS] n, Unicode# U+006E (110)                        |
| `O` (O)      | U+004F (79)                 | Verwechslungsgefahr mit der [Grundziffer][#BASIC_DIGITS] 0, Unicode# U+0030 (48)                                                                       |
| `Ư` (Ư)      | U+01AF (431)                | Verwechslungsgefahr mit einer Kombination aus dem Buchstaben U - Unicode# U+0055 (85) - und einem Apostroph (´)                                        |
| `ǁ` (ǁ)      | U+01C1 (449)                | Verwechslungsgefahr mit einer Kombination aus zwei senkrechten Strichen (|) - Unicode# U+007C (124) -                                                  |
| `Ձ` (Ձ)      | U+0541 (1345)               | Verwechslungsgefahr mit der [Grundziffer][#BASIC_DIGITS] 2 - Unicode# U+0032 (50) -                                                                    |
| `Ʒ` (Ʒ)      | U+01B7 (439)                | Verwechslungsgefahr mit der [Grundziffer][#BASIC_DIGITS] 3 - Unicode# U+0033 (51) -                                                                    |
| `ȝ` (ȝ)      | U+021D (541)                | Verwechslungsgefahr mit der [Grundziffer][#BASIC_DIGITS] 3 - Unicode# U+0033 (51) -                                                                    |
| `б` (б)      | U+0431 (1073)               | Verwechslungsgefahr mit der [Aliasziffer][#ALIAS_DIGITS] 6 - Unicode# U+0036 (54) -                                                                    |
| ` ܑ ` ( ܑ)      | U+0711 (1809)               | Kombinierendes Zeichen (Markierung ohne Extrabreite), benötigt ein vorangestelltes Zeichen und kann mit anderen Zeichen verwechselt werden             |
| `£` (£)      | U+00A3 (163)                | Verwechslungsgefahr mit der britischen Währungseinheit Pfund                                                                                           |
| `§` (§)      | U+00A7 (167)                | Reserviert für ggf. zukünftige Zwecke                                                                                                                  |
| `·` (·)      | U+00B7 (183)                | Reserviert für ggf. zukünftige Zwecke                                                                                                                  |
| `µ` (µ)      | U+00B5 (181)                | Reserviert für ggf. zukünftige Zwecke                                                                                                                  |
| `¿` (¿)      | U+00BF (191)                | Reserviert für ggf. zukünftige Zwecke                                                                                                                  |
| *diverse*    | U+0300 (768) - U+036F (879) | Kombinierende diakritische Zeichen benötigen ein vorangestelltes Zeichen und können mit anderen Zeichen verwechselt werden                             |
| *unsichtbar* | U+00AD (173)                | Zeichen (bedingter Trennstrich) ist nur in manchen Editoren sichtbar                                                                                   |

## 3  Basen ##

Es gibt zwei Arten von Basen:

- [Grundbasen][#BASIC_BASES] und
- [Erweiterte Basen][#EXTENDED_BASES]

### 3.1  Grundbasen ###

Eine Grundbasis ist ausschließlich eine Primzahl.

Sie ist entweder

- eine [ComPriFacNot-Grundziffer][#BASIC_DIGITS] oder
- eine Primzahl, die in einem anderen Zahlensystem als ComPriFacNot dargestellt wird

Die Notation von Nicht-ComPriFacNot-Grundziffern erfolgt in runden Klammern wie folgt:

| Zahlensystem | Notation                     | Beispiel |
|--------------|------------------------------|----------|
| Dezimal      | (#&lt;_Dezimalzahl_&gt;)     | (#127)   |
| Hexadezimal  | ($&lt;_Hexadezimalzahl_&gt;) | ($ABC)   |
| Oktal        | (0&lt;_Oktalzahl_&gt;)       | (0127)   |

Zur besseren Lesbarkeit können bei Dezimalzahlen Gruppen von drei Ziffern und bei Hexadezimalzahlen
Gruppen von vier Ziffern mit jeweils einem Unterstrich (_) getrennt werden (in Anlehnung an die
Programmiersprache Java):

| Zahlensystem | Notation                     | Beispiel  |
|--------------|------------------------------|-----------|
| Dezimal      | (#&lt;_Dezimalzahl_&gt;)     | (#1_237)  |
| Hexadezimal  | ($&lt;_Hexadezimalzahl_&gt;) | ($A_BCDE) |

Auf die Verwendung von Punkten oder Kommata als Gruppierungszeichen bei Dezimalzahlen wurde bewußt
verzichtet, da dies je nach I18N-Gebietsschema unterschiedlich interpretiert werden kann (so ist
z. B. in den USA ein Komma als Gruppierungszeichen üblich und ein Punkt als Dezimaltrenner, in
Deutschland genau umgekehrt - was zu Verwechslungen beim I18N-übergreifenden Datenaustausch führen
könnte).

Ebenso wurde auf die Verwendung von Leerzeichen als sonst übliche Gruppierungszeichen bei
Hexadezimalzahlen bewußt verzichtet, da ComPriFacNot-Zahlen grundsätzlich keine Leerzeichen
enthalten.

Hexadezimalzahlen werden in Großbuchstaben notiert.

### 3.2  Erweiterte Basen ###

Eine erweiterte Basis kann entweder

- eine [Grundbasis][#BASIC_BASES] oder
- eine [ComPriFacNot-Aliasziffer][#ALIAS_DIGITS]

sein.

## 4  Exponenten ##

Der Exponent 1 wird weggelassen.

### 4.1  Standardnotation ###

Exponenten ab 2 werden mit hochgestellten Zeichen im Dezimalformat geschrieben. Exponenten ab 1.000
können zur besseren Lesbarkeit das Makron "¯" - Unicode# U+00AF (175) - als Gruppierungszeichen von
jeweils 3 Ziffern verwenden:

| Exponent (dezimal)   | Notation       | Unicode#                                                            |
|---------------------:|---------------:|---------------------------------------------------------------------|
| 1                    | _&lt;kein&gt;_ | ./.                                                                 |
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
| 1.000                | ¹¯⁰⁰⁰          | U+00B9 (185) U+00AF (175) U+2070 (8304) U+2070 (8304) U+2070 (8304) |
...

Die Hochstellung erfolgt allein unter Verwendung von Unicode-Zeichen und darf **nicht** durch
HTML-Tags wie etwa ```<sup>532</sup>``` erfolgen, damit ComPriFacNot von HTML unabhängig bleibt.

### 4.2  Alternativnotation ###

Alternativ kann der Exponent auch im ComPriFacNot-Format angegeben werden, indem das
Karet-Zeichen ("^") verwendet wird und der ComPriFacNot-formatierte Exponent in Klammern dahinter
ohne Leerzeichen folgt.

#### 4.2.1  Beispiel ####

> ^(532²)

ist identisch mit

> ⁶⁰

Als Bestandteil einer [Grundkomponente][#BASIC_COMPONENTS] muss die [ComPriFacNot-Zahl][#NUMBERS]
eine [Grundzahl][#BASIC_NUMBERS] sein; als Bestandteil einer
[Erweiterten Komponente][#EXTENDED_COMPONENTS] kann sie auch eine
[Erweiterte Zahl][#EXTENDED_NUMBERS] sein.

Da die [Standardnotation][#DEFAULT_NOTATION] (mit hochgestellten Dezimalzahlen) deutlich kompakter
ist, und das C in ComPriFacNot ja das Ziel einer möglichst kompakten Notation beschreibt, wird sie
als Ausgabeformat empfohlen; die [Alternativnotation][#ALTERNATE_NOTATION] (mit dem Karet-Zeichen
"^" und der eingeklammerten ComPriFacNot-Zahl) sollte allenfalls als Eingabeformat verwendet werden,
z. B. in einem Eingabedialogfeld.

## 5  Komponenten ##

Es gibt zwei Komponentenarten:

- [Grundkomponenten][#BASIC_COMPONENTS] und
- [Erweiterte Komponenten][#EXTENDED_COMPONENTS]

### 5.1  Grundkomponenten ###

Eine Grundkomponente besteht entweder

- nur aus einer [Grundbasis][#BASIC_BASES] (keine Potenz, also ohne [Exponent][#EXPONENTS]) oder
- aus einer Potenz, bestehend aus einer [Grundbasis][#BASIC_BASES] und einem
  [Exponenten][#EXPONENTS]

Bei Potenzen steht zwischen der [Grundbasis][#BASIC_BASES] und dem [Exponenten][#EXPONENTS] kein
Leerzeichen.

Beispiele für Grundkomponenten ohne Potenzen:

- 2
- 3
- 5
- 7
- B
- D
- (#127)
- ($ABC)

Beispiele für Grundkomponenten mit Potenzen:

- 2²
- 3²
- 2³
- (#127)²
- ($ABC)³

### 5.2  Erweiterte Komponenten ###

Eine erweiterte Komponente besteht entweder

- eine [Grundkomponente][#BASIC_COMPONENTS] oder
- einer [Erweiterten Basis][#EXTENDED_BASES] (keine Potenz, also ohne [Exponten][#EXPONENTS]) oder
- einer Potenz, bestehend aus einer [Erweiterten Basis][#EXTENDED_BASES] und einem
  [Exponenten][#EXPONENTS]

Beispiele für erweiterte Komponenten (ohne [Grundkomponenten][#BASIC_COMPONENTS]) ohne Potenzen:

- 4
- 6
- 8
- 9

Beispiele für erweiterte Komponenten (ohne [Grundkomponenten][#BASIC_COMPONENTS]) mit Potenzen:

- 4²
- 6³
- 8²
- 9³

## 6  Zahlen ##

### 6.1  Natürliche Zahlen ###

Dieses Kapitel beschreibt den Aufbau [natürlicher Zahlen (ℕ)][NATURAL_NUMBERS]. In der Mathematik
wird unterschieden zwischen Natürlichen Zahlen mit (ℕ₀) oder ohne der 0 (ℕ₁). Natürlich Zahlen im
Kontext von ComPriFacNot sind alle nicht-negativen ganze Zahlen, also alle positiven ganze Zahlen
zzgl. der 0 (ℕ₀).

Anders als bei [Additionssystemen][SIGN_VALUE_NOTATION] werden bei ComPriFacNot die
[Komponenten][#COMPONENTS] der Zahl nicht addiert, sondern multipliziert.

Eine natürliche Zahl hat folgenden Aufbau:

> &lt;_Komponente #1_&gt;[&lt;_Komponente #2_&gt;[&lt;_Komponente #3_&gt;[...
> &lt;_Komponente #n_&gt;]]]

Zwischen den einzelnen [Komponenten][#COMPONENTS] wird kein Leerzeichen verwendet.

Da die einzelnen [Komponenten][#COMPONENTS] multipliziert werden, spielt die Reihenfolge der
[Komponenten][#COMPONENTS] mathematisch betrachtet zwar keine Rolle
([Kommutativgesetz][COMMUTATIVE_PROPERTY]), im Sinne der Einheitlichkeit bei der Darstellung wird
jedoch empfohlen, die Komponenten in absteigender Reihenfolge ihrer Ziffernwerte anzuordnen,
unabhängig davon, ob es sich dabei um [Grund-][#BASIC_DIGITS] oder [Aliasziffern][#ALIAS_DIGITS]
handelt, und ob und ggf. welchen Exponenten eine Ziffer hat, d. h. z. B. zuerst die 5er, danach die
4er, dann die 3er und zuletzt die 2er-[Komponente][#COMPONENTS].

### 6.2  Vorzeichen ###

Ein Vorzeichen kann sein:

- "+" (Plus-Zeichen) für positive Zahlen
- "-" (Minus-Zeichen) für negative Zahlen

Das Plus-Zeichen für positive Zahlen und der 0 kann entfallen.

### 6.3  Ganze Zahlen ###

[Ganze Zahlen (ℤ)][INTEGER] bestehen aus einem optionalen Vorzeichen und einer
[ℕ₀ natürlichen Zahl einschl. 0][#NATURAL_NUMBERS] und haben folgenden Aufbau:

> [&lt;_Vorzeichen_&gt;]&lt;_Natürliche Zahl_&gt;

Das Vorzeichen für positive Zahlen und der 0 kann entfallen.

### 6.4  Rationale Zahlen ###

[Rationale Zahlen (ℚ)][RATIONAL_NUMBERS] sind Quotienten aus zwei [ganzen Zahlen][#INTEGERS], wobei
der Divisor (Nenner) nicht 0 sein darf.

Rationale Zahlen werden auch Bruchzahlen genannt.

#### 6.4.1  Scheinbrüche ####

Ist der Betrag des Quotienten eine [ganze Zahl][#INTEGERS], z. B. wenn der Divisor (Nenner) eine 1
oder -1 ist oder der Betrag des Dividenden (Zählers) ein Vielfaches des Betrages des Divisors
(Nenners), handelt es sich um einen Scheinbruch. In diesem Fall kann eine Kürzung des Bruchs zu
einer [ganzen Zahl][#INTEGERS] vorgenommen werden:

```diff
6
─ = 6 : 2 = 3
2
```

#### 6.4.2  Echte Brüche ####

Ist der Betrag des Quotienten kleiner als 1, d. h. der Betrag des Dividenden (Zählers) kleiner als
der Betrag des Divisors (Nenners), so handelt es sich um einen echten Bruch:

```diff
2
─ = 2 : 3 < 1
3
```

#### 6.4.3  Gemischte Brüche ####

Ist der Quotient größer als 1, d. h. der Betrag des Dividenden (Zählers) größer als der Betrag des
Divisors (Nenners), so kann der Dividend (Zähler) in eine Summe aufgespaltet werden, wobei ein
Summand ein Vielfaches des Betrags des Divisors (Nenners) entspricht, z. B.

```diff
7   6 + 1   6   1       1     1
─ = ───── = ─ + ─ = 3 + ─ = 3 ─
2     2     2   2       2     2
```

Hierbei handelt es sich um einen gemischten Bruch, bestehend aus einer [ganzen Zahl][#INTEGERS] und
einem [echten Bruch][#PROPER_FRACTIONS].

#### 6.4.4  Mahematische Schreibweise ####

Mathematische Schreibweise eines [echten Bruchs][#PROPER_FRACTIONS]:

```diff
<Zähler>
────────
<Nenner>
```

oder

```diff
<Zähler> : <Nenner>
```

Mathematische Schreibweise eines [gemischten Bruchs][#MIXED_NUMBERS]:

```diff
             <Zähler>
<Ganze Zahl> ────────
             <Nenner>
```

oder

```diff
<Ganze Zahl> + <Zähler> : <Nenner>
```

#### 6.4.5  Positive Bruchzahlen ####

In ComPriFacNot werden positive Bruchzahlen wie folgt notiert:

> [&lt;_Natürliche Zahl_&gt;"+"]&lt;_Zähler_&gt;/&lt;_Nenner_&gt;

Die [Natürliche Zahl][#NATURAL_NUMBERS] vor dem Bruch kann samt Pluszeichen entfallen, falls es sich
um eine 0 handelt.

Für &lt;_Zähler_&gt; und &lt;_Nenner_&gt; gilt:

- falls sie [Natürliche Zahlen][#NATURAL_NUMBERS] sind, brauchen sie nicht eingeklammert zu werden;
  die implizite Multiplikation der unmittelbar aufeinanderfolgenden [Komponenten][#COMPONENTS] hat
  bei ComPriFacNot eine höhere [Präzedenz][PRECEDENCE] als die durch das Divisionszeichen "/"
  signalisierte explizite Division
- falls sie [Rationale Zahlen][#RATIONAL_NUMBERS], aber keine [Natürlichen Zahlen][#NATURAL_NUMBERS]
  sind, d. h. einen Bruch enthalten, müssen sie allerdings eingeklammert werden

Es werden keine Leerzeichen vor oder nach dem Pluszeichen ("+"), dem Divisionszeichen "/" oder
etwaigen Klammern verwendet.

Beispiele:

- 2/753
- 5+2/753
- (1/2)/753
- 5+(1/2)/753
- 5+2/(1/753)
- 5+(1/2)/(1/753)
- 5+(1+2/3)/(2+1/(3+2/3))

#### 6.4.6  Negative Bruchzahlen ####

In ComPriFacNot werden negative Bruchzahlen wie folgt notiert:

> "-"["("]&lt;_Natürliche Zahl_&gt;"+"&lt;_Zähler_&gt;/&lt;_Nenner_&gt;[")"]

Die Klammer hinter dem einleitenden Minuszeichen und die abschließende Klammer kann entfallen, wenn
die [Natürliche Zahl][#NATURAL_NUMBERS] eine 0 ist; in diesem Fall entfällt auch die Angabe der
[Natürlichen Zahl][#NATURAL_NUMBERS] selbst und des Pluszeichens vor dem Bruch.

Für &lt;_Zähler_&gt; und &lt;_Nenner_&gt; gilt:

- falls sie [Natürliche Zahlen][#NATURAL_NUMBERS] sind, brauchen sie nicht eingeklammert zu werden;
  die implizite Multiplikation der unmittelbar aufeinanderfolgenden [Komponenten][#COMPONENTS] hat
  bei ComPriFacNot eine höhere [Präzedenz][PRECEDENCE] als die durch das Divisionszeichen "/"
  signalisierte explizite Division
- falls sie [Rationale Zahlen][#RATIONAL_NUMBERS], aber keine [Natürlichen Zahlen][#NATURAL_NUMBERS]
  sind, d. h. einen Bruch enthalten, müssen sie allerdings eingeklammert werden

Es werden keine Leerzeichen vor oder nach dem Minuszeichen ("-"), dem Pluszeichen ("+") oder dem
Divisionszeichen "/" verwendet.

Beispiele:

- -2/753
- -(5+2/753)
- -(1/2)/753
- -(5+(1/2)/753)
- -(5+2/(1/753))
- -(5+(1/2)/(1/753))
- -(5+(1+2/3)/(2+1/(3+2/3)))

### 6.5  Darstellungsformen ###

Für alle Zahlenarten ([Natürliche Zahlen][#NATURAL_NUMBERS], [Ganze Zahlen][#INTEGERS] und
[Rationale Zahlen][#RATIONAL_NUMBERS])  gibt es jeweils zwei Darstellungsformen der
[Zahlen][#NUMBERS]:

- [Grundzahlen][#BASIC_NUMBERS] und
- [Erweiterte Zahlen][#EXTENDED_NUMBERS]

#### 6.5.1  Grundzahlen ####

Grundzahlen bestehen ausschließlich aus [Grundkomponenten][#BASIC_COMPONENTS], die ihrerseits
ausschließlich aus [Grundbasen][#BASIC_BASES]  (die wiederum ihrerseits ausschließlich aus
[Grundziffern][#BASIC_DIGITS] bestehen) und ggf. [Exponenten][#EXPONENTS] bestehen.

Diese Notation ist das empfohlene Format für maschinelle (nicht unbedingt menschenlesbare) Zwecke
(z. B. als Übergabeformat für ein anderes Computersystem oder beim Speichern auf einem Datenträger
oder in einer Datenbanktabelle). Da bei diesem Format keine [Aliasziffern][#ALIAS_DIGITS] verwendet
werden dürfen, entfällt der Schritt des eventuellen Übersetzens von bzw. nach
[Aliasziffern][#ALIAS_DIGITS] sowohl beim liefernden als auch empfangenden System.

#### 6.5.2  Erweiterte Zahlen ####

Erweiterte Zahlen bestehen aus [Erweiterten Komponenten][#EXTENDED_COMPONENTS], die ihrerseits aus
[Erweiterten Basen][#EXTENDED_BASES] (die wiederum ihrerseits aus [Grundziffern][#BASIC_DIGITS] oder
aber auch [Aliasziffern][#ALIAS_DIGITS] bestehen) sowie ggf. [Exponenten][#EXPONENTS] bestehen
können.

Diese Notation ist das empfohlene Format für menschenlesbare Zwecke (z. B. Anzeigen auf dem
Bildschirm oder Verwendung in Texten wie Dokumenten oder Büchern).

#### 6.5.3  Beispiele ####

##### 6.5.3.1  Natürliche Zahlen einschl. 0 #####

| Dezimalzahl | Hexadezimalzahl | ComPriFacNot-[Grundzahl][#BASIC_NUMBERS] | ComPriFacNot-[Erweiterte Zahl][#EXTENDED_NUMBERS] | Bemerkungen |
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
|       1.000 | `3E8` | 5³2³ | k |
|       1.024 | `400` | 2¹⁰ | K |
|       5.000 | `1388` | 5⁴2³ | ↁ |
|      10.000 | `2710` | 5⁴2⁴ | ↂ |
|      50.000 | `C350` | 5⁵2⁴ | ↇ |
|     100.000 | `1.86A0` | 5⁵2⁵ | ↈ |
|         10⁶ | `F.4240` | 5⁶2⁶ | m |
|      1.024² | `10.0000` | 2²⁰ | M |
|         10⁹ | `3B9A.CA00` | 5⁹2⁹ | g |
|      1.024³ | `4000.0000` | 2³⁰ | G |
|        10¹² | `E8.D4A5.1000` | 5¹²2¹² | t |
|      1.024⁴ | `100.0000.0000` | 2⁴⁰ | T |
|        10¹⁵ | `3.8D7E.A4C6.8000` | 5¹⁵2¹⁵ | p |
|      1.024⁵ | `4.0000.0000.0000` | 2⁵⁰ | P |
|        10¹⁸ | `DE0.B6B3.A764.0000` | 5¹⁸2¹⁸ | x |
|      1.024⁶ | `1000.0000.0000.0000` | 2⁶⁰ | X |
|        10²¹ | ??? | 5²¹2²¹ | z |
|      1.024⁷ | `40.0000.0000.0000.0000` | 2⁷⁰ | Z |
|        10²⁴ | ??? | 5²⁴2²⁴ | y |
|      1.024⁸ | `1.0000.0000.0000.0000.0000` | 2⁸⁰ | Y |

##### 6.5.3.2  Rationale Zahlen ohne Natürliche Zahlen #####

| Dezimalzahl | ComPriFacNot-[Grundzahl][#BASIC_NUMBERS] | ComPriFacNot-[Erweiterte Zahl][#EXTENDED_NUMBERS] | Bemerkungen |
|------------:|------------------|-----------|---|
|         1/2 |  1/2 | 1/2 |
|       3 1/2 |  3+1/2 | 3+1/2 |
|        -1/2 |  -1/2 | -1/2 |
|       5 1/4 |  5+1/2² | 5+1/4 |
|      -5 1/4 |  -(5+1/2²) | -(5+1/4) |

##### 6.5.3.3  Kreiszahl π #####

> __ALLE ANGABEN OHNE GEWÄHR!!!__

| Dezimalzahl | ComPriFacNot-[Grundzahl][#BASIC_NUMBERS] | ComPriFacNot-[Erweiterte Zahl][#EXTENDED_NUMBERS] | Bemerkungen |
|------------:|-----------------|-----------|---|
|           3 | 3 | 3 | Kreiszahl π ohne Nachkommastelle |
|         3,1 | 3+1/52 | 3+1/A | Kreiszahl π mit 1 Nachkommastelle |
|        3,14 | 3+7/5²2 | 3+7/Ⅼ | Kreiszahl π mit 2 Nachkommastellen |
|        22/7 | B2/7 | B2/7 | Kreiszahl π p₁/q₁ ≈ 3,14285... |
|     333/106 | (#37)3²/(#53)2 | (#37)9/(#53)2 | Kreiszahl π p₂/q₂ ≈ 3,1415094... |
|     355/113 | (#71)5/(#113) | (#71)5/(#113) | Kreiszahl π p₃/q₃ ≈ 3,141592920... |
| 103.993/33.102 | (#103_993)/(#613)3³2 | (#103_993)/(#613)92 | Kreiszahl π p₄/q₄ ≈ 3,141592653011... |
| 104.348/33.215 | (#1_373)(#19)2²/(#73)D75 | (#1_373)(#19)4/(#73)D75 | Kreiszahl π p₅/q₅ ≈ 3,141592653921... |
| 4.272.943/1.360.120 | (#4_272_943)/(#919)(#37)52³ | (#4_272_943)/(#919)(#37)85 | Kreiszahl π p₁₀/q₁₀ ≈ 3,141592653589389... |
| 21.053.343.141/6.701.487.259 | (#14_007_547)(#167)3²/(#14_887)(#4_457)(#101) | (#14_007_547)(#167)9/(#14_887)(#4_457)(#101) | Kreiszahl π p₂₀/q₂₀ ≈ 3,141592653589793238462381... |

## 7  ⎈ Navigation ##

[🔙 Zurück](Home)
