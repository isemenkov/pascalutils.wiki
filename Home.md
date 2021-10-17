Welcome to the pascalutils wiki!

PascalUtils is an object library for delphi and FreePascal of data structures that implements syntactic sugar similar to that of other modern languages as far as syntax allows.

### Table of contents

  * [Requierements](#requirements)
  * [Installation](#installation)
  * [Usage](#usage)
  * [Data structures](#data-structures)
    * [TAny](https://github.com/isemenkov/pascalutils/wiki/TAny)
    * [TOptional](https://github.com/isemenkov/pascalutils/wiki/TOptional)
    * [TResult](https://github.com/isemenkov/pascalutils/wiki/TResult)
    * [TVoidResult](https://github.com/isemenkov/pascalutils/wiki/TVoidResult)
    * [TDataSize](https://github.com/isemenkov/pascalutils/wiki/TDataSize)
    * [TTimeInterval](https://github.com/isemenkov/pascalutils/wiki/TTimeInterval)
    * [TPair](https://github.com/isemenkov/pascalutils/wiki/TPair)
    * [TTuple](https://github.com/isemenkov/pascalutils/wiki/TTuple)
    * [TVariant](https://github.com/isemenkov/pascalutils/wiki/TVariant)
    * [TBinaryFunctor](https://github.com/isemenkov/pascalutils/wiki/TBinaryFunctor)
      * [TUnsortablefunctor](https://github.com/isemenkov/pascalutils/wiki/TBinaryFunctor#tunsortablefunctor)
      * [TDefaultCompareFunctor](https://github.com/isemenkov/pascalutils/wiki/TBinaryFunctor#tdefaultcomparefunctor)
      * [TDefaultLessFunctor](https://github.com/isemenkov/pascalutils/wiki/TBinaryFunctor#tdefaultlessfunctor)
      * [TDefaultGreaterFunctor](https://github.com/isemenkov/pascalutils/wiki/TBinaryFunctor#tdefaultgreaterfunctor)
      * [TDefaultEqualFunctor](https://github.com/isemenkov/pascalutils/wiki/TBinaryFunctor#tdefaultequalfunctor)
      * [TDefaultPairKeyCompareFunctor](https://github.com/isemenkov/pascalutils/wiki/TBinaryFunctor#tdefaultpairkeycomparefunctor)
    * [API.CString](https://github.com/isemenkov/pascalutils/wiki/API.CString)
  * [Errors processing](#errors-processing)
    * [TArrayErrorsStack](https://github.com/isemenkov/pascalutils/wiki/TArrayErrorsStack)
    * [TListErrorsStack](https://github.com/isemenkov/pascalutils/wiki/TListErrorsStack)
  * [Iterators](#iterators)
    * [TForwardIterator](https://github.com/isemenkov/pascalutils/wiki/TForwardIterator)
    * [TBidirectionalIterator](https://github.com/isemenkov/pascalutils/wiki/TBidirectionalIterator)
    * [TEnumerator](https://github.com/isemenkov/pascalutils/wiki/TEnumerator)
    * [TFilterEnumerator](https://github.com/isemenkov/pascalutils/wiki/TFilterEnumerator)
    * [TAccumulate](https://github.com/isemenkov/pascalutils/wiki/TAccumulate)
    * [TMap](https://github.com/isemenkov/pascalutils/wiki/TMap)

### Requirements

* [Embarcadero (R) Rad Studio](https://www.embarcadero.com)
* [Free Pascal Compiler](http://freepascal.org)
* [Lazarus IDE](http://www.lazarus.freepascal.org/)



Library is tested for 

- Embarcadero (R) Delphi 10.3 on Windows 7 Service Pack 1 (Version 6.1, Build 7601, 64-bit Edition)
- FreePascal Compiler (3.2.0) and Lazarus IDE (2.0.10) on Ubuntu Linux 5.8.0-33-generic x86_64



### Installation

Get the sources and add the *source* directory to the project search path. For FPC add the *source* directory to the *fpc.cfg* file.



### Usage

Clone the repository `git clone https://github.com/isemenkov/pascalutils`.

Add the unit you want to use to the `uses` clause.