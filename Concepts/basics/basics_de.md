# ComPriFacNot (Compact Prime Factor Notation): Grundlagen #

Version: 1.7, 2021-11-28  
Seit: 1.0, 2021-11-26

## 0  Seiteninhalt ##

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

## 1  Einführung ##

ComPriFacNot (Compact Prime Factor Notation) ist ein Ansatz, die Primfaktoren einer [rationalen Zahl](#64--rationale-zahlen) möglichst kompakt darzustellen.

Die Darstellung einer [rationalen Zahl](#64--rationale-zahlen) in Primfaktoren ist einerseits zwar "Mathematischer Zucker", erschwert jedoch beim Lesen der Zahl, beim Aussprechen der Zahl und beim Kommunizieren der Zahl an andere Systeme.

Daher wurde ein Ansatz entwickelt, der die Primfaktoren so darstellt, dass sie noch gut lesbar sind, andererseits aber auch gut an andere Systeme weitergegeben werden können.

Die ComPriFacNot-Zahlen bestehen aus [Komponenten](#5--komponenten), die ihrerseits aus [Basen](#3--basen) bestehen, die wiederum ihrerseits jeweils aus  [Ziffern](#2--ziffern) und ggf. [Exponenten](#4--exponenten) bestehen.

Alle Elemente verwenden ausschließlich unformatierte Unicode-Zeichen ([Plain text](https://de.wikipedia.org/wiki/Plain_text)), so dass

- die Darstellung ohne HTML-Auszeichnungen möglich und
- eine Wertzuweisung in einem Computerprogramm zu einem Datenfeld in nur einer einzigen Code-Zeile möglich ist.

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

- [Grundziffern](#22--grundziffern) und
- [Aliasziffern](#23--aliasziffern)

Bei den auf Buchstaben basierenden ComPriFacNot-Ziffern wird sehrwohl zwischen Groß- und Kleinbuchstaben unterschieden, und in einigen Fällen werden auch diakritische Zeichen verwendet (z. B. "Ā"), so dass aus unterschiedlichen Inspirationsquellen eine möglichst große Vereinigungsmenge gebildet werden konnte.

Die Ziffern sind in folgender Reihenfolge von anderen Systemen inspiriert:

1. [Dezimalziffern](https://de.wikipedia.org/wiki/Dezimalsystem#Ziffern)
2. [Hexadezimalziffern](https://de.wikipedia.org/wiki/Hexadezimalsystem)
3. [SI-Präfixen](https://de.wikipedia.org/wiki/Vors%C3%A4tze_f%C3%BCr_Ma%C3%9Feinheiten):
   1. Binäre (KiBi, MeBi, GiBi, TeBi, PeBi, ExBi, ZeBi und YoBi) mit Großbuchstaben
   2. Dezimale (Kilo, Mega, Giga, Tera, Peta, Exa, Zetta und Yotta) mit Kleinbuchstaben
4. [Base64](https://de.wikipedia.org/wiki/Base64)
5. [Base62](https://de.wikipedia.org/wiki/Base62)
6. [Römischen Ziffern](https://de.wikipedia.org/wiki/R%C3%B6mische_Zahlschrift)
7. [Unicode](https://unicode.org/)
8. [EBCDIC 500](https://de.wikipedia.org/wiki/Extended_Binary_Coded_Decimal_Interchange_Code#EBCDIC_500)

### 2.1  Erste Primzahlen ###

> __ALLE ANGABEN OHNE GEWÄHR!!!__

2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97, 101, 103, 107, 109, 113, 127, 131, 137, 139, 149, 151, 157, 163, 167, 173, 179, 181, 191, 193, 197, 199, 211, 223, 227, 229, 233, 239, 241, 251, 257, 263, 269, 271, ...

### 2.2  Grundziffern ###

Grundziffern sind 0 und 1 sowie ausschließlich die [ersten 9 Primzahlen](#21--erste-primzahlen) von 2 bis 23 (dezimal).

Es werden folgende Grundziffern verwendet:

| Primzahl-Index | ComPriFacNot-Grundziffer | Unicode#    | Ursprung                      | Wert als Dezimalzahl | Wert als Hexadezimalzahl |
|---------------:|:------------------------:|-------------|-------------------------------|---------------------:|-------------------------:|
|            ./. | 0                        | U+0030 (48) | Ziffer 0 im Dezimalsystem     | 0                    | 0                        |
|            ./. | 1                        | U+0031 (49) | Ziffer 1 im Dezimalsystem     | 1                    | 1                        |
|              1 | 2                        | U+0032 (50) | Ziffer 2 im Dezimalsystem     | 2                    | 2                        |
|              2 | 3                        | U+0033 (51) | Ziffer 3 im Dezimalsystem     | 3                    | 3                        |
|              3 | 5                        | U+0035 (53) | Ziffer 5 im Dezimalsystem     | 5                    | 5                        |
|              4 | 7                        | U+0037 (54) | Ziffer 7 im Dezimalsystem     | 7                    | 7                        |
|              5 | B                        | U+0042 (66) | Ziffer B im Hexadezimalsystem | 11                   | B                        |
|              6 | D                        | U+0044 (68) | Ziffer D im Hexadezimalsystem | 13                   | D                        |
|              7 | H                        | U+0048 (72) | Zeichen H in Base62 Code 17   | 17                   | 11                       |
|              8 | J                        | U+004A (74) | Zeichen J in Base62 Code 19   | 19                   | 13                       |
|              9 | N                        | U+004E (78) | Zeichen N in Base62 Code 23   | 23                   | 17                       |

### 2.3  Aliasziffern ###

Aliasziffern sind Abkürzungen von ComPriFacNot-[Grundzahlen](#651--grundzahlen) und können ihrerseits als Ziffern von [Erweiterten Basen](#32--erweiterte-basen) verwendet werden.

Die Zuordnung von [Aliasziffern](#23--aliasziffern) zu [Grundzahlen](#651--grundzahlen) ist ein-eindeutig, d. h. es gibt keine zwei oder mehr verschiedene Aliasziffern zu derselben [Grundzahl](#651--grundzahlen).

Es ist aber möglich, daß ein- und dieselbe [Grundzahl](#651--grundzahlen), die keiner [Aliasziffer](#23--aliasziffern) zugeordnet ist, in verschiedenen [Erweiterten Zahlen](#652--erweiterte-zahlen) mit unterschiedlichen Kombinationen aus [Aliasziffern](#23--aliasziffern) und [Grund-](#22--grundziffern) oder [Aliasziffern](#23--aliasziffern) dargestellt werden kann: Die Dezimalzahl 20 hat die ComPriFacNot-[Grundzahl](#651--grundzahlen) 52², und sowohl für 52 -&gt; A als auch für 2² -&gt; 4 gibt es jeweils eine [Aliasziffer](#23--aliasziffern), so dass es zwei [Erweiterte Zahlen](#652--erweiterte-zahlen) gibt, nämlich A2 und 54.

Es wird empfohlen, beim Packen von [Grundzahlen](#651--grundzahlen) zu [Erweiterten Zahlen](#652--erweiterte-zahlen) die Liste der Aliase in absteigender Reihenfolge - sortiert nach dem Dezimalwert - abzuarbeiten, so daß immer dieselbe [Erweiterte Zahl](#652--erweiterte-zahlen) bei dem Packprozess herauskommt, und es nicht dem Zufall überlassen bleibt, ob - um bei dem obigen Beispiel zu bleiben - die ComPriFacNot-[Grundzahl](#651--grundzahlen) 52² zur [Erweiterten Zahl](#652--erweiterte-zahlen) A2 oder in 54 gepackt wird.

Aliasziffern, sortiert nach

1. Ziffern
2. Lateinische Buchstaben (zuerst lexikalisch, dann nach Unicode, d. h. zuerst Großbuchstaben ohne diakritische Zeichen, dann Kleinbuchstaben ohne diakritische Zeichen, dann mit diakritischen Zeichen)
3. Sonderzeichen nach Unicode#

| Com­Pri­Fac­Not-Aliasziffer | Uni­code#      | Ursprung                                    | Zugrunde­liegende Com­Pri­Fac­Not-[Grundzahl](#651--grundzahlen) | Entsprechung im Dezimal­system | Entsprechung im Hexadezimalsystem |
|:------------------------:|---------------|---------------------------------------------|----------------------------------:|-----------------------------------------:|---------------------------------------------:|
| 4                        | U+0034 (52)   | Ziffer 4 im Dezimalsystem                   | 2²     | 4      | 4                          |
| 6                        | U+0036 (54)   | Ziffer 6 im Dezimalsystem                   | 32     | 6      | 6                          |
| 8                        | U+0038 (56)   | Ziffer 8 im Dezimalsystem                   | 2³     | 8      | 8                          |
| 9                        | U+0039 (57)   | Ziffer 9 im Dezimalsystem                   | 3²     | 9      | 9                          |
| A                        | U+0041 (65)   | Ziffer A im Hexadezimalsystem               | 52     | 10     | A                          |
| Ā                        | U+0100 (256)  | Ziffer Ā für Unicode# 256 (dezimal)         | 2⁸     | 256    | 100                        |
| Ȁ                        | U+0200 (512)  | Ziffer Ȁ für Unicode# 512 (dezimal)         | 2⁹     | 512    | 200                        |
| C                        | U+0043 (67)   | Ziffer C im Hexadezimalsystem               | 32²    | 12     | C                          |
| E                        | U+0045 (69)   | Ziffer E im Hexadezimalsystem               | 72     | 14     | E                          |
| F                        | U+0046 (70)   | Ziffer F im Hexadezimalsystem               | 53     | 15     | F                          |
| G                        | U+0047 (71)   | SI-Präfix GiBi (Gi)                         | 2³⁰    | 1.024³ | 4000.0000                  |
| g                        | U+0067 (103)  | SI-Präfix Giga (G)                          | 5⁹2⁹   | 10⁹    | 3B9A.CA00                  |
| h                        | U+0068 (104)  | SI-Präfix Hekto                             | 5²2²   | 100    | 64                         |
| K                        | U+004B (75)   | SI-Präfix Kibi (Ki)                         | 2¹⁰    | 1.024  | 400                        |
| k                        | U+006B (107)  | SI-Präfix Kilo                              | 5³2³   | 1.000  | 3E8                        |
| M                        | U+004D (77)   | SI-Präfix MeBi (Mi)                         | 2²⁰    | 1.024² | 10.0000                    |
| m                        | U+006D (109)  | SI-Präfix Mega (M)                          | 5⁶2⁶   | 10⁶    | F.4240                     |
| P                        | U+0050 (80)   | SI-Präfix PeBi (Pi)                         | 2⁵⁰    | 1.024⁵ | 4.000.000.0000             |
| p                        | U+0070 (112)  | SI-Präfix Peta (P)                          | 5¹⁵2¹⁵ | 10¹⁵   | 3.8D7E.A4C6.8000           |
| Q                        | U+0051 (81)   | Ziffer Q im Base64 für Code 16 (dezimal)    | 2⁴     | 16     | 10                         |
| T                        | U+0054 (84)   | SI-Präfix TeBi (Ti)                         | 2⁴⁰    | 1.024⁴ | 100.0000.0000              |
| t                        | U+0074 (116)  | SI-Präfix Tera (T)                          | 5¹²2¹² | 10¹²   | E8.D4A5.1000               |
| W                        | U+0057 (87)   | Zeichen W im Base62 für Code 32 (dezimal)   | 2⁵     | 32     | 20                         |
| X                        | U+0058 (88)   | SI-Präfix ExBi (Ei)                         | 2⁶⁰    | 1.024⁶ | 1000.0000.0000.0000        |
| x                        | U+0078 (120)  | SI-Präfix Exa (E)                           | 5¹⁸2¹⁸ | 10¹⁸   | DE0.B6B3.A764.0000         |
| Z                        | U+005A (90)   | SI-Präfix ZeBi (Zi)                         | 2⁷⁰    | 1.024⁷ | 40.0000.0000.0000.0000     |
| z                        | U+007A (122)  | SI-Präfix Zetta (Z)                         | 5²¹2²¹ | 10²¹   | ???                        |
| Y                        | U+0059 (89)   | SI-Präfix YoBi (Yi)                         | 2⁸⁰    | 1.024⁸ | 1.0000.0000.0000.0000.0000 |
| y                        | U+0079 (121)  | SI-Präfix Yotta (Y)                         | 5²⁴2²⁴ | 10²⁴   | ???                        |
| @                        | U+0040 (64)   | Zeichen @ für Unicode# 64 (dezimal)         | 2⁶     | 64     | 40                         |
| Ø                        | U+00D8 (216)  | Zeichen Ø in EBCDIC 500 Code# 128 (dezimal) | 2⁷     | 128    | 80                         |
| Ⅼ                        | U+216C (8556) | Römische Ziffer Ⅼ                           | 5²2    | 50     | 32                         |
| Ⅾ                        | U+216E (8558) | Römische Ziffer Ⅾ                           | 5³2²   | 500    | 1F4                       |
| ↁ                        | U+2181 (8577) | Römische Ziffer ↁ                           | 5⁴2³   | 5.000  | 1388                      |
| ↂ                       | U+2182 (8578) | Römische Ziffer ↂ                          | 5⁴2⁴   | 10.000 | 2710                       |
| ↇ                        | U+2187 (8583) | Römische Ziffer ↇ                          | 5⁵2⁴   | 50.000  | C350                      |
| ↈ                       | U+2188 (8584) | Römische Ziffer ↈ                          | 5⁵2⁵   | 100.000 | 1.86A0                    |

## 3  Basen ##

Es gibt zwei Arten von Basen:

- [Grundbasen](#31--grundbasen) und
- [Erweiterte Basen](#32--erweiterte-basen)

### 3.1  Grundbasen ###

Eine Grundbasis ist ausschließlich eine Primzahl.

Sie ist entweder

- eine [ComPriFacNot-Grundziffer](#22--grundziffern) oder
- eine Primzahl, die in einem anderen Zahlensystem als ComPriFacNot dargestellt wird

Die Notation von Nicht-ComPriFacNot-Grundziffern erfolgt in runden Klammern wie folgt:

| Zahlensystem | Notation | Beispiel   |
|--------------|----------|-----------------------|
| Dezimal      | (#&lt;_Dezimalzahl_&gt;) | (#127) |
| Hexadezimal  | ($&lt;_Hexadezimalzahl_&gt;) | ($ABC) |
| Oktalzahl    | (0&lt;_Oktalzahl_&gt;) | (0127) |

Zur besseren Lesbarkeit können bei Dezimalzahlen Gruppen von drei Ziffern und bei Hexadezimalzahlen Gruppen von vier Ziffern mit jeweils einem Unterstrich (_) getrennt werden (in Anlehnung an die Programmiersprache Java):

| Zahlensystem | Notation | Beispiel   |
|--------------|----------|-----------------------|
| Dezimal      | (#&lt;_Dezimalzahl_&gt;) | (#1_237) |
| Hexadezimal  | ($&lt;_Hexadezimalzahl_&gt;) | ($A_BCDE) |

Auf die Verwendung von Punkten oder Kommata als Gruppierungszeichen bei Dezimalzahlen wurde bewußt verzichtet, da dies länderspezifisch unterschiedlich interpretiert werden kann (so ist z. B. in den USA ein Komma als Gruppierungszeichen üblich und ein Punkt als Dezimaltrenner, in Deutschland genau umgekehrt - was zu Verwechslungen beim internationalen Datenaustausch führen könnte).

Ebenso wurde auf die Verwendung von Leerzeichen als sonst übliche Gruppierungszeichen bei Hexadezimalzahlen bewußt verzichtet, da ComPriFacNot-Zahlen grundsätzlich keine Leerzeichen enthalten.

Hexadezimalzahlen werden in Großbuchstaben notiert.

### 3.2  Erweiterte Basen ###

Eine erweiterte Basis kann entweder

- eine [Grundbasis](#31--grundbasen) oder
- eine [ComPriFacNot-Aliasziffer](#23--aliasziffern)

sein.

## 4  Exponenten ##

Der Exponent 1 wird weggelassen.

### 4.1  Standardnotation ###

Exponenten ab 2 werden mit hochgestellten Zeichen im Dezimalformat geschrieben. Exponenten ab 1.000 können zur besseren Lesbarkeit das Makron "¯" - Unicode# U+00AF (175) - als Gruppierungszeichen von jeweils 3 Ziffern verwenden:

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

Die Hochstellung erfolgt allein unter Verwendung von Unicode-Zeichen und darf **nicht** durch HTML-Tags wie etwa ```<sup>532</sup>``` erfolgen, damit ComPriFacNot von HTML unabhängig bleibt.

### 4.2  Alternativnotation ###

Alternativ kann der Exponent auch im ComPriFacNot-Format angegeben werden, indem das Karet-Zeichen ("^") verwendet wird und der ComPriFacNot-formatierte Exponent in Klammern dahinter ohne Leerzeichen folgt.

#### 4.2.1  Beispiel ####

> ^(532²)

ist identisch mit

> ⁶⁰

Im Kontext einer [Grundkomponente](#51--grundkomponenten) muss die [ComPriFacNot-Zahl](#6--zahlen) eine [Grundzahl](#651--grundzahlen) sein; im Kontext einer [Erweiterten Komponente](#52--erweiterte-komponenten) kann sie auch eine [Erweiterte Zahl](#652--erweiterte-zahlen) sein.

Da die [Standardnotation](#41--standardnotation) (mit hochgestellten Dezimalzeichen) deutlich kompakter ist, und das C in ComPriFacNot ja das Ziel einer möglichst kompakten Notation beschreibt, wird sie als Ausgabeformat empfohlen; die [Alternativnotation](#42--alternativnotation) (mit dem Karet-Zeichen "^" und der eingeklammerten ComPriFacNot-Zahl) sollte allenfalls als Eingabeformat verwendet werden, z. B. in einem Eingabedialogfeld.

## 5  Komponenten ##

Es gibt zwei Komponentenarten:

- [Grundkomponenten](#51--grundkomponenten) und
- [Erweiterte Komponenten](#52--erweiterte-komponenten)

### 5.1  Grundkomponenten ###

Eine Grundkomponente besteht entweder

- nur aus einer [Grundbasis](#31--grundbasen) (keine Potenz, also ohne [Exponent](#4--exponenten)) oder
- aus einer Potenz, bestehend aus einer [Grundbasis](#31--grundbasen) und einem [Exponenten](#4--exponenten)

Bei Potenzen erfolgt zwischen der [Grundbasis](#31--grundbasen) und dem [Expontenten](#4--exponenten) kein Leerzeichen.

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

- eine [Grundkomponente](#51--grundkomponenten) oder
- einer [Erweiterten Basis](#32--erweiterte-basen) (keine Potenz, also ohne [Exponten](#4--exponenten)) oder
- einer Potenz, bestehend aus einer [Erweiterten Basis](#32--erweiterte-basen) und einem [Exponenten](#4--exponenten)

Beispiele für erweiterte Komponenten (ohne [Grundkomponenten](#51--grundkomponenten)) ohne Potenzen:

- 4
- 6
- 8
- 9

Beispiele für erweiterte Komponenten (ohne [Grundkomponenten](#51--grundkomponenten)) mit Potenzen:

- 4²
- 6³
- 8²
- 9³

## 6  Zahlen ##

### 6.1  Natürliche Zahlen ###

Dieses Kapitel beschreibt den Aufbau [natürlicher Zahlen (ℕ)](https://de.wikipedia.org/wiki/Nat%C3%BCrliche_Zahl). In der Mathematik wird unterschieden zwischen Natürlichen Zahlen mit (ℕ₀) oder ohne der 0 (ℕ₁). Natürlich Zahlen im Kontext von ComPriFacNot sind alle positiven ganze Zahlen zzgl. der 0, also ℕ₀.

Anders als bei [Additionssystemen](https://de.wikipedia.org/wiki/Additionssystem) werden bei ComPriFacNot die [Komponenten](#5--komponenten) der Zahl nicht addiert, sondern multipliziert.

Eine natürliche Zahl hat folgenden Aufbau:

> &lt;_Komponente #1_&gt;[&lt;_Komponente #2_&gt;[&lt;_Komponente #3_&gt;[...&lt;_Komponente #n_&gt;]]]

Zwischen den einzelnen [Komponenten](#5--komponenten) wird kein Leerzeichen verwendet.

Da die einzelnen [Komponenten](#5--komponenten) multipliziert werden, spielt die Reihenfolge der [Komponenten](#5--komponenten) mathematisch betrachtet zwar keine Rolle ([Kommutativgesetz](https://de.wikipedia.org/wiki/Kommutativgesetz)), im Sinne der Einheitlichkeit bei der Darstellung wird jedoch empfohlen, die Komponenten in absteigender Reihenfolge ihrer Ziffernwerte anzuordnen, unabhängig davon, ob es sich dabei um [Grund-](#22--grundziffern) oder [Aliasziffern](#23--aliasziffern) handelt, und ob und ggf. welchen Exponenten eine Ziffer hat, d. h. z. B. zuerst die 5er, danach die 4er, dann die 3er und zuletzt die 2er-[Komponente](#5--komponenten).

### 6.2  Vorzeichen ###

Ein Vorzeichen kann sein:

- "+" (Plus-Zeichen) für positive Zahlen
- "-" (Minus-Zeichen) für negative Zahlen

Das Plus-Zeichen für positive Zahlen und der 0 kann entfallen.

### 6.3  Ganze Zahlen ###

[Ganze Zahlen (ℤ)](https://de.wikipedia.org/wiki/Ganze_Zahl) bestehen aus einem optionalen Vorzeichen und einer [ℕ₀ natürlichen Zahl einschl. 0](#61--natürliche-zahlen) und haben folgenden Aufbau:

> [&lt;_Vorzeichen_&gt;]&lt;_Natürliche Zahl_&gt;

Das Vorzeichen für positive Zahlen und der 0 kann entfallen.

### 6.4  Rationale Zahlen ###

[Rationale Zahlen (ℚ)](https://de.wikipedia.org/wiki/Rationale_Zahl) sind Quotienten aus zwei [ganzen Zahlen](#63--ganze-zahlen), wobei der Divisor (Nenner) nicht 0 sein darf.

Rationale Zahlen werden auch Bruchzahlen genannt.

#### 6.4.1  Scheinbrüche ####

Ist der Betrag des Quotienten eine [ganze Zahl](#63--ganze-zahlen), z. B. wenn der Divisor (Nenner) eine 1 oder -1 ist oder der Betrag des Dividenden (Zählers) ein Vielfaches des Betrages des Divisors (Nenners), handelt es sich um einen Scheinbruch. In diesem Fall kann eine Kürzung des Bruchs zu einer [ganzen Zahl](#63--ganze-zahlen) vorgenommen werden:

```diff
6
─ = 6 : 2 = 3
2
```

#### 6.4.2  Echte Brüche ####

Ist der Betrag des Quotienten kleiner als 1, d. h. der Betrag des Dividenden (Zählers) kleiner als der Betrag des Divisors (Nenners), so handelt es sich um einen echten Bruch:

```diff
2
─ = 2 : 3 < 1
3
```

#### 6.4.3  Gemischte Brüche ####

Ist der Quotient größer als 1, d. h. der Betrag des Dividenden (Zählers) größer als der Betrag des Divisors (Nenners), so kann der Dividend (Zähler) in eine Summe aufgespaltet werden, wobei ein Summand ein Vielfaches des Betrags des Divisors (Nenners) entspricht, z. B.

```diff
7   6 + 1   6   1       1     1
─ = ───── = - + - = 3 + - = 3 -
2     2     2   2       2     2
```

Hierbei handelt es sich um einen gemischten Bruch, bestehend aus einer [ganzen Zahl](#63--ganze-zahlen) und einem [echten Bruch](#642--echte-brüche).

#### 6.4.4  Mahematische Schreibweise ####

Mathematische Schreibweise eines [echten Bruchs](#642--echte-brüche):

```diff
<Zähler>
────────
<Nenner>
```

oder

```diff
<Zähler> : <Nenner>
```

Mathematische Schreibweise eines [gemischten Bruchs](#643--gemischte-brüche):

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

Die [Natürliche Zahl](#61--natürliche-zahlen) vor dem Bruch kann samt Pluszeichen entfallen, falls es sich um eine 0 handelt.

Für &lt;_Zähler_&gt; und &lt;_Nenner_&gt; gilt:

- falls sie [Natürliche Zahlen](#61--natürliche-zahlen) sind, brauchen sie nicht eingeklammert zu werden; die implizite Multiplikation der unmittelbar aufeinanderfolgenden [Komponenten](#5--komponenten) hat bei ComPriFacNot eine höhere [Präzedenz](https://de.wikipedia.org/wiki/Operatorrangfolge) als die durch das Divisionszeichen "/" signalisierte explizite Division
- falls sie [Rationale Zahlen](#64--rationale-zahlen), aber keine [Natürlichen Zahlen](#61--natürliche-zahlen) sind, d. h. einen Bruch enthalten, müssen sie allerdings eingeklammert werden

Es werden keine Leerzeichen vor oder nach dem Pluszeichen ("+"), dem Divisionszeichen "/" oder etwaigen Klammern verwendet.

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

Die Klammer hinter dem einleitenden Minuszeichen und die abschließende Klammer kann entfallen, wenn die [Natürliche Zahl](#61--natürliche-zahlen) eine 0 ist; in diesem Fall entfällt auch die Angabe der [Natürlichen Zahl](#61--natürliche-zahlen) selbst und des Pluszeichens vor dem Bruch.

Für &lt;_Zähler_&gt; und &lt;_Nenner_&gt; gilt:

- falls sie [Natürliche Zahlen](#61--natürliche-zahlen) sind, brauchen sie nicht eingeklammert zu werden; die implizite Multiplikation der unmittelbar aufeinanderfolgenden [Komponenten](#5--komponenten) hat bei ComPriFacNot eine höhere [Präzedenz](https://de.wikipedia.org/wiki/Operatorrangfolge) als die durch das Divisionszeichen "/" signalisierte explizite Division
- falls sie [Rationale Zahlen](#64--rationale-zahlen), aber keine [Natürlichen Zahlen](#61--natürliche-zahlen) sind, d. h. einen Bruch enthalten, müssen sie allerdings eingeklammert werden

Es werden keine Leerzeichen vor oder nach dem Minuszeichen ("-"), dem Pluszeichen ("+") oder dem Divisionszeichen "/" verwendet.

Beispiele:

- -2/753
- -(5+2/753)
- -(1/2)/753
- -(5+(1/2)/753)
- -(5+2/(1/753))
- -(5+(1/2)/(1/753))
- -(5+(1+2/3)/(2+1/(3+2/3)))

### 6.5  Darstellungsformen ###

Für alle Zahlenarten ([Natürliche Zahlen](#61--natürliche-zahlen), [Ganze Zahlen](#63--ganze-zahlen) und [Rationale Zahlen](#64--rationale-zahlen))  gibt es jeweils zwei Darstellungsformen der [Zahlen](#6--zahlen):

- [Grundzahlen](#651--grundzahlen) und
- [Erweiterte Zahlen](#652--erweiterte-zahlen)

#### 6.5.1  Grundzahlen ####

Grundzahlen bestehen ausschließlich aus [Grundkomponenten](#51--grundkomponenten), die ihrerseits ausschließlich aus [Grundbasen](#31--grundbasen)  (die wiederum ihrerseits ausschließlich aus [Grundziffern](#22--grundziffern) bestehen) und ggf. [Exponenten](#4--exponenten) bestehen.

Diese Notation ist das empfohlene Format für maschinelle (nicht unbedingt menschenlesbare) Zwecke (z. B. als Übergabeformat für ein anderes Computersystem oder beim Speichern auf einem Datenträger oder in einer Datenbanktabelle). Da bei diesem Format keine [Aliasziffern](#23--aliasziffern) verwendet werden dürfen, entfällt der Schritt des eventuellen Übersetzens von bzw. nach [Aliasziffern](#23--aliasziffern) sowohl beim liefernden als auch empfangenden System.

#### 6.5.2  Erweiterte Zahlen ####

Erweiterte Zahlen bestehen aus [Erweiterten Komponenten](#52--erweiterte-komponenten), die ihrerseits aus [Erweiterten Basen](#32--erweiterte-basen) (die wiederum ihrerseits aus [Grundziffern](#22--grundziffern) oder aber auch [Aliasziffern](#23--aliasziffern) bestehen) sowie ggf. [Exponenten](#4--exponenten) bestehen können.

Diese Notation ist das empfohlene Format für menschenlesbare Zwecke (z. B. Anzeigen auf dem Bildschirm oder Verwendung in Texten wie Dokumenten oder Büchern).

#### 6.5.3  Beispiele ####

##### 6.5.3.1  Natürliche Zahlen einschl. 0 #####

| Dezimalzahl | Hexadezimalzahl | ComPriFacNot-[Grundzahl](#651--grundzahlen) | ComPriFacNot-[Erweiterte Zahl](#652--erweiterte-zahlen) | Bemerkungen |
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

| Dezimalzahl | ComPriFacNot-[Grundzahl](#651--grundzahlen) | ComPriFacNot-[Erweiterte Zahl](#652--erweiterte-zahlen) | Bemerkungen |
|------------:|------------------|-----------|---|
|         1/2 |  1/2 | 1/2 |
|       3 1/2 |  3+1/2 | 3+1/2 |
|        -1/2 |  -1/2 | -1/2 |
|       5 1/4 |  5+1/2² | 5+1/4 |
|      -5 1/4 |  -(5+1/2²) | -(5+1/4) |

##### 6.5.3.3  Kreiszahl π #####

> __ALLE ANGABEN OHNE GEWÄHR!!!__

| Dezimalzahl | ComPriFacNot-[Grundzahl](#651--grundzahlen) | ComPriFacNot-[Erweiterte Zahl](#652--erweiterte-zahlen) | Bemerkungen |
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
