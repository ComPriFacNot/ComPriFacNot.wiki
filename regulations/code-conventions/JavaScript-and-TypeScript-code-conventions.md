# JavaScript and TypeScript code conventions #

Author(s): see [git history](JavaScript-and-TypeScript-code-conventions/_history)  
Version: 1.4, 2021-12-12  
Since: 1.0, 2021-12-12

<!-- Print margin: 100 columns                                                                   -->

<!-- TOC begin: The Table of Contents is generated on every save action in Visual Studio Code, so
                never edit it manually!!! -->

## 0  Table of Contents ##

- [JavaScript and TypeScript code conventions](#javascript-and-typescript-code-conventions)
  - [0  Table of Contents](#0--table-of-contents)
  - [1  TypeScript over JavaScript](#1--typescript-over-javascript)
    - [1.1  Preference](#11--preference)
    - [1.2  Source code location](#12--source-code-location)
    - [1.3  Compiled code location](#13--compiled-code-location)
    - [1.4  Exceptions](#14--exceptions)
  - [2  Naming conventions](#2--naming-conventions)
    - [2.1  Non-global and/or variable fields](#21--non-global-andor-variable-fields)
    - [2.2  Global constant fields](#22--global-constant-fields)
    - [2.3  Prefixes](#23--prefixes)
    - [2.4  Exceptions](#24--exceptions)
      - [2.4.1  Derived logic from variable/field name](#241--derived-logic-from-variablefield-name)
      - [2.4.2  Loop variables](#242--loop-variables)
  - [3  `const`, `let` and `var`](#3--const-let-and-var)
  - [4  `public`, `protected`, `private`](#4--public-protected-private)
  - [5  Data encapsluation (getter/setter)](#5--data-encapsluation-gettersetter)
  - [6  Sort order](#6--sort-order)
  - [7  Language](#7--language)
    - [7.1  Technical names](#71--technical-names)
    - [7.2  Non-JSDoc comments](#72--non-jsdoc-comments)
    - [7.3  JSDoc comments](#73--jsdoc-comments)
  - [8  JSDoc](#8--jsdoc)
    - [8.1  Header](#81--header)
      - [8.1.1  `@author`](#811--author)
      - [8.1.2  `@version` and `@since`](#812--version-and-since)
    - [8.2  Members and functions](#82--members-and-functions)

<!-- TOC end -->

## 1  TypeScript over JavaScript ##

### 1.1  Preference ###

Whenever possible TypeScript shoud used as preferred source language in the JavaScript environment.

### 1.2  Source code location ###

The TypeScript is located in a folder with the name `src` (or a subfolder of it) to signal that this
is the acutally source code as input for the TypeScript compiler.

### 1.3  Compiled code location ###

The compiled JavaScript is located in a folder with the name `generated` (or a subfolder of it) to
signal that this is generated code, that must not be modified.

Do not use `target` as folder name for generated files, as `target` is associated with a folder that
is out of source control (`.gitignore`).

### 1.4  Exceptions ###

If pure JavaScript is needed,

- comment the reason of unusability of TypeScript in the file header and
- use TypeScript hints in the JSDoc, e. g. `/** @type {string} */`, so that the editor (e. g. Visual
  Studio Code) can assume the type of the field or variable, if not introspectable.

## 2  Naming conventions ##

### 2.1  Non-global and/or variable fields ###

To avoid naming confusions like this:

```javascript
class ClassWithoutPrefixedFieldNames {
    name;

    setName(name) {
        this.name = name;
    }
}
```

The field names (except global constants) are to prefix like this:

```javascript
class ClassWithPrefixedFieldNames {
    ivName;

    setName(pvName) {
        this.ivName = pvName;
    }
}
```

The name components are delimited without an underscore and written in "smallCamelCase" like
 `prefixFirstSecondThird`.

### 2.2  Global constant fields ###

Global constant fields have no prefix and are written in capital letters. The name components
are delimited by an underscore like 'FIRST_SECOND_THIRD'.

### 2.3  Prefixes ###

Following prefixes are to use:

| Context       | Declaration | Prefix | Naming         | Example            |
|---------------|-------------|--------|----------------|--------------------|
| global        | const       | ./.    | Capital        | FIRST_SECOND_THIRD |
| global        | let         | gv     | smallCamelCase | gvFirstSecondThird |
| static/class  | (let)       | cv     | smallCamelCase | cvFirstSecondThird |
| instance      | (let)       | iv     | smallCamelCase | ivFirstSecondThird |
| local/block   | const       | lc     | smallCamelCase | lcFirstSecondThird |
| local/block   | let         | lv     | smallCamelCase | lvFirstSecondThird |

Examples:

```javascript
const GLOBAL_CONSTANT_ONE = 1;
let gvGlobalVariableOne = null;
if (gvGlobalVariableOne == null) {
    const lcBlockConstantOne = 1;
    let lvBlockVariableOne = null;
}

function demoFunction() {
    const lcLocalConstantOne = 1;
    let lvLocalVariableOne = null;
    if (gvGlobalVariableOne == null) {
        const lcBlockConstantTwo = 2;
        let lvBlockVariableTwo = null;
    }
}

class DemoClass {
    static cvClassVariableOne = 1;
    ivInstanceVariableTwo = 2;

    demoMethod() {
        const lcLocalConstantOne = 1;
        let lvLocalVariableOne = null;
        if (DemoClass.cvClassVariableOne == 1) {
            const lcBlockConstantTwo = 2;
            let lvBlockVariableTwo = null;
            this.ivInstanceVariableTwo = 3;
        }
    }
}
```

### 2.4  Exceptions ###

#### 2.4.1  Derived logic from variable/field name ####

If the code uses logic that requires direct field access and/or derives something from the field
names, and the prefixes disturb something, the prefixes can be omitted. In these cases the
exception is to document in comment.

#### 2.4.2  Loop variables ####

The prefixes for local/block-level variables can be omitted in `for`-loops for the loop variables,
e. g. `for (let i = 0; i < 10; i++) ...`.

## 3  `const`, `let` and `var` ##

Whenever possible use `const` instead of `let`. Never use `var`.

## 4  `public`, `protected`, `private` ##

Use the lowest possible visibility and level up if necessary only.

## 5  Data encapsluation (getter/setter) ##

Avoid direct field access from class-external code. Use data access methods (getter/setter) instead.

Advantages:

- You can set a breakpoint in the data access methods (getter/setter) when needed on debugging
- You can log read- and write actions if needed by adding logging logic in the data access methods
- You can set separate the access level (private/protected/public) for getter and setter and so
  create a private field with public read-only access over the public getter and private write
  access over the private setter
- You can start the getter/setter with simple indirect field access logic first and enhance the
  getter/setter with more logic later
- You can create lazy initialized fields by getters that validate the initialization status of a
  field first, eventually run the initialization logic when needed, and afterwards give the result

Disadvantages:

- More code
- More develop time needed

Example:

```javascript
class GoodEncpasulated {

    private static cvClassVariableOne;

    static getClassVariableOne() {
        return GoodEncapsulated.cvClassVariableOne;
    }

    static private setClassVariableOne(pvValue) {
        GoodEncapsulated.cvClassVariableOne = pvValue;
    }

    private ivInstanceVariableTwo;

    getInstanceVariableTwo() {
        return this.ivInstanceVariableTwo;
    }

    private setInstanceVariableTwo(pvValue) {
        this.ivInstanceVariableTwo = pvValue;
    }

}
```

## 6  Sort order ##

Within classes use following sort order:

1. Nested classes
2. Static fields
3. Static initalizer (`static {...}`)
4. Static methods ordered by name
5. Instance fields
6. Constructor (`constructor(...){...}`)
7. Instance methods ordered by name

If possible order fields by name, too; if necessary group fields by their name, so that they
stay together when sort by name.

Bad example:

```javascript
mondayHits;
tuesdayHits;
wednesdayHits;
thursdayHits;

mondayVisits;
tuesdayVisits;
wednesdayVisits;
thursdayVisits;
```

> Sorted by groups first and by logic second, but not sorted by name over all

Good example:

```javascript
hits1Monday;
hits2Tuesday;
hits3Wednesday;
hits4Thursday;

visits1Monday;
visits2Tuesday;
visits3Wednesday;
visits4Thursday;
```

> Sorted by groups first and by logic second as well as by name over all

## 7  Language ##

To

- underline the international character and claim of this project and
- reach as many beneficiaries (consumers/users) and contributors as possible,

we support and prefer English as the (currently) most spoken and/or understood language of the
world.

### 7.1  Technical names ###

Technical names, e. g.

- Folder names
- File names (exception: Wiki pages)
- variable names
- constant names
- field names
- identifier (IDs), e. g. in HTML elements

are named in English only.

As the header of Wiki pages is defered from their file name, regional Wiki pages (e. g. German
translation of an English page) may have Non-English names.

### 7.2  Non-JSDoc comments ###

Non-JSDoc comments

- end-of-line (`// ...`)
- block (`/* ... */`)

are written in English only.

### 7.3  JSDoc comments ###

JDDoc comments (`/** ... */`) may be written either

- monolingual in English or
- bi-/polylingual in English plus one ore more other languages

If monolingual, no prefix is needed.

If bi-/polylingual, the languages are introduced by the I18N language code (e. g. `en` for English;
`de` for German), encapsulated by colons (`:`).

Bilingual Example:

```javascript
/**
 * :en: Getter for {@link ivName}
 * :de: Getter für {@link ivName}
 * 
 * @param {string} pvName
 *                  :en: Name to set
 *                  :de: Zu setzender Name
 */
setName(pvName) {
    this.ivName = pvName;
}
```

In bi-/polylingual JSDocs it is not necessary to use the bi-/polylingual everywhere; e. g. the
JSDoc header (method description) could be bi-/polylingual, whereas the parameters are commented in
English only.

## 8  JSDoc ##

The program documentation is written in-code by JSDoc.

The file headers and public members (fields/methods) **must** have JSDoc.

Protected members (fields/methods) and functions **should** have JSDoc.

Private members (fields/methods), variables and constants **may** have JSDoc.

### 8.1  Header ###

The file header has following mandatory JSDoc elements (monolingual example):

```javascript
/**
 * Description of the class.
 * 
 * @author see git history
 * @version V.v, yyyy-mm-dd
 * @since 1.0, yyyy-mm-dd
 */
class BestClassOfTheWorld() {
    ...
}
```

#### 8.1.1  `@author` ####

To avoid privacy issues, the names of the author(s) are unascribed here. Instead there is a notice
to use the git history. This could be a problem if the file names are renamed or moved, as some git
clients (e. g. GitHub itself) do not use the `git log --follow` option to heuristically find out
full history of renamed and/or moved objects. Some other clients (e. g. Eclipse, Visual Studio
Code with the installed GitLens extension) support the full history.

#### 8.1.2  `@version` and `@since` ####

The date parts of the `@since` and `@version` tags are formatted in the extended ISO 8601 format
(with parantheses between the date parts).

The version number `V.v` consists of a major (`V`) and a minor (`v`) version number part and starts
with `1.0` for the first committed version of the file.

On every update of the file, the minor version number is increased by 1, so the second version of
the file has the version number `1.1`, the third `1.2` and so on. If the minor version number
reached 9, the next version resets the minor version number to 0 and increases the major version
number by 0. The concept of "semantic versioning" is **not** used here.

When you compare two file versions, you will appreciate it, if version numbers are given as the
file date is no reliable indication of which file is newer and which file is older.

### 8.2  Members and functions ###

The JSDoc of members (fields/methods) and function has the following mandatory elements
(monolingual example):

```javascript
/**
 * Description of the method.
 * 
 * @param {string} pvVar1 Description of pvVar1
 * @param {number} pvVar2 Description of pvVar2
 * @returns {string} Description of the result of the method
 * @since 1.1, yyyy-mm-dd
 */
theBestFunctionOfTheWorld(pvVar1: string, pvVar2: number): string {
    ...
}
```

The `@since` tag has to be omitted if it is version `1.0` (`@since` tag with version `1.0` is used
at class level only).
