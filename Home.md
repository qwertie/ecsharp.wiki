# Introduction

This is the Wiki for http://Loyc.net. I haven't quite decided which things should go on the Wiki and which things should go on the main web site... TBD. Generally the web site should be the first place you visit; it will link back to the wiki where applicable.

## Important concepts

- [Loyc trees](Loyc trees)
- [LES](LES)
- [Standard Imperative Language](SIL)

## Project list ##

There's a folder in `Src/` and a .csproj file for each of these bullet points.

* [Loyc.Essentials]: A library of interfaces and small services that are "missing" from the MS BCL.
* [Loyc.Collections]: [VLists](http://www.codeproject.com/Articles/26171/VList-data-structures-in-C), persistent hashtables (Set/MSet/Map/MMap), [ALists](http://www.codeproject.com/Articles/568095/The-List-Trifecta-Part-1), etc.
* [Loyc.Syntax]: Loyc trees, LES printer and parser, SourceRange/SourcePos, helper classes for lexing/parsing, CodeSymbols
* [Loyc.Utilities]: Miscellaneous code; notably contains a bunch of geometry algorithms and extension methods.
* [Tests project]: Front end that invokes most of the unit tests. Also, some random benchmark code.
* [LLLPG]: The Loyc LL(k) Parser Generator
* [MiniTestRunner]: Unit test runner (very incomplete)
* [Baadia]: Drawing program for making boxes and arrows diagrams (very incomplete)
* [LEL]: Loyc expression language compiler (barely started)
* [Ecs]: Enhanced C# compiler (barely started)

## Other links

GitHub: https://github.com/qwertie/Loyc
Home page: http://loyc.net
Blog: http://loyc.net/blog
