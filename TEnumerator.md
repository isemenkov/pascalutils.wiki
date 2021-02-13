### Table of contents

  * [About](#about)
  * [TOptionalValue](#toptionalvalue)
  * [Create](#create)
  * [Iterate](#iterate)
      * [FirstEntry](#firstentry)
    * [TIterator](#titerator)
      * [HasValue](#hasvalue)
      * [Next](#next)
      * [Value](#value)
      * [Index](#index)

### About

Class adds counter to an iterable object and returns it like in a Python language.

```pascal
uses
  utils.enumerate;
  
type
  generic TEnumerator<V; Iterator> = class
```

`Iterator` is a [forward iterator](https://github.com/isemenkov/pascalutils/wiki/TForwardIterator) implemented object.



### TOptionalValue

If macro `{$USE_OPTIONAL}` is defined, then all methods return a [TOptionalValue](https://github.com/isemenkov/pascalutils/blob/master/source/utils.optional.pas) wrapper, otherwise V. 

```pascal
uses
  utils.optional;

type
  TOptionalValue = {$IFDEF FPC}specialize{$ENDIF} TOptional<V>;
```



### Create

A new enumerator can be created by call its constructor.

```pascal
constructor Create (AIterator : Iterator; AStartIndex : Integer = 0);
```

`AIterator` is a [forward iterator](https://github.com/isemenkov/pascalutils/wiki/TForwardIterator) implemented object.

`AStartIndex` is counter start index value.

###### Example

```pascal
uses
  container.list, utils.functor, utils.enumerate;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  TIntegerListEnumerator = {$IFDEF FPC}specialize{$ENDIF} TEnumerator<Integer, TIntegerList.TIterator>;
  
var
  list : TIntegerList;
  enumerator : TIntegerListEnumerator;
  
begin
  list := TIntegerList.Create;
  enumerator := TIntegerListEnumerator.Create(list.FirstEntry, 0);
  
  FreeAndNil(enumerator);
  FreeAndNil(list);
end;
```



### Iterate

It is possible to iterate for TEnumerator values using `in` operator. Each value would present as [TEnumerator.TIterator](https://github.com/isemenkov/pascalutils/wiki/TEnumerator#titerator) object.

```pascal
uses
  utils.enumerate;
  
type
  generic TEnumerator<V; Iterator> = class
  type
    TIterator = class
  end;
```

###### Example

```pascal
uses
  container.list, utils.functor, utils.enumerate;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  TIntegerListEnumerator = {$IFDEF FPC}specialize{$ENDIF} TEnumerator<Integer, TIntegerList.TIterator>;
  
var
  list : TIntegerList;
  enumerator : TIntegerListEnumerator;
  iterator : TIntegerListEnumerator.TIterator;
  
begin
  list := TIntegerList.Create;
  enumerator := TIntegerListEnumerator.Create(list.FirstEntry, 0);
  for iterator in enumerator do
    ;
  
  FreeAndNil(enumerator);
  FreeAndNil(list);
end;
```

#### FirstEntry

Retrive the first entry.

```pascal
function FirstEntry : TIterator;
```

###### Example

```pascal
uses
  container.list, utils.functor, utils.enumerate;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  TIntegerListEnumerator = {$IFDEF FPC}specialize{$ENDIF} TEnumerator<Integer, TIntegerList.TIterator>;
  
var
  list : TIntegerList;
  enumerator : TIntegerListEnumerator;
  iterator : TIntegerListEnumerator.TIterator;
  
begin
  list := TIntegerList.Create;
  enumerator := TIntegerListEnumerator.Create(list.FirstEntry, 0);
  
  iterator := enumerator.FirstEntry;
  while iterator.HasValue do
  begin
  
  	iterator := iterator.Next;
  end;
  
  FreeAndNil(enumerator);
  FreeAndNil(list);
end;
```

#### TIterator

##### HasValue

Return true if iterator has correct value.

```pascal
function HasValue : Boolean;
```

###### Example

```pascal
uses
  container.list, utils.functor, utils.enumerate;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  TIntegerListEnumerator = {$IFDEF FPC}specialize{$ENDIF} TEnumerator<Integer, TIntegerList.TIterator>;
  
var
  list : TIntegerList;
  enumerator : TIntegerListEnumerator;
  iterator : TIntegerListEnumerator.TIterator;
  
begin
  list := TIntegerList.Create;
  enumerator := TIntegerListEnumerator.Create(list.FirstEntry, 0);
  for iterator in enumerator do
  begin
    if iterator.HasValue then
      ;
  end;
  
  FreeAndNil(enumerator);
  FreeAndNil(list);
end;
```

##### Next

Retrieve the iterator for next entry.

```pascal
function Next : TIterator;
```

###### Example

```pascal
uses
  container.list, utils.functor, utils.enumerate;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  TIntegerListEnumerator = {$IFDEF FPC}specialize{$ENDIF} TEnumerator<Integer, TIntegerList.TIterator>;
  
var
  list : TIntegerList;
  enumerator : TIntegerListEnumerator;
  iterator : TIntegerListEnumerator.TIterator;
  
begin
  list := TIntegerList.Create;
  enumerator := TIntegerListEnumerator.Create(list.FirstEntry, 0);
  for iterator in enumerator do
  begin
    
    if iterator.Next.HasValue then
      ;
  end;
  
  FreeAndNil(enumerator);
  FreeAndNil(list);
end;
```

##### Value

To get value use Value property.

```pascal
property Value : {$IFNDEF USE_OPTIONAL}V{$ELSE}TOptionalValue{$ENDIF};
```

###### Example

```pascal
uses
  container.list, utils.functor, utils.enumerate;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  TIntegerListEnumerator = {$IFDEF FPC}specialize{$ENDIF} TEnumerator<Integer, TIntegerList.TIterator>;
  
var
  list : TIntegerList;
  enumerator : TIntegerListEnumerator;
  iterator : TIntegerListEnumerator.TIterator;
  
begin
  list := TIntegerList.Create;
  enumerator := TIntegerListEnumerator.Create(list.FirstEntry, 0);
  for iterator in enumerator do
  begin
    writeln(iterator.Value);
   
  end;
  
  FreeAndNil(enumerator);
  FreeAndNil(list);
end;
```

##### Index

Get current item index.

```pascal
property Index : Integer;
```

###### Example

```pascal
uses
  container.list, utils.functor, utils.enumerate;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  TIntegerListEnumerator = {$IFDEF FPC}specialize{$ENDIF} TEnumerator<Integer, TIntegerList.TIterator>;
  
var
  list : TIntegerList;
  enumerator : TIntegerListEnumerator;
  iterator : TIntegerListEnumerator.TIterator;
  
begin
  list := TIntegerList.Create;
  enumerator := TIntegerListEnumerator.Create(list.FirstEntry, 0);
  for iterator in enumerator do
  begin
    writeln(iterator.Value);
    writeln(iterator.Index);
  end;
  
  FreeAndNil(enumerator);
  FreeAndNil(list);
end;
```