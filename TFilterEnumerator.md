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

### About

Class provides filtering enumerator by [TUnaryFunctor](https://github.com/isemenkov/pascalutils/wiki/TUnaryFunctor).

```pascal
uses
  utils.enumerate;
  
type
  TFilterEnumerator<V; Iterator; Functor> = class
```

`Iterator` is a [forward iterator](https://github.com/isemenkov/pascalutils/wiki/TForwardIterator) implemented object.

`Functor` is a [unary functor](https://github.com/isemenkov/pascalutils/wiki/TUnaryFunctor) for filtering elements.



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
constructor Create (AIterator : Iterator; AFilter : Functor);
```

`AIterator` is a [forward iterator](https://github.com/isemenkov/pascalutils/wiki/TForwardIterator) implemented object.

`AFilter` is unary functor for filtering elements. 

###### Example

```pascal
uses
  container.list, utils.functor, utils.enumerate;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  
  TGreaterZeroFunctor = class({$IFDEF FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Boolean>)
  public
    function Call(AValue : Integer) : Boolean; override;
    begin
      Result := AValue > 0;
    end;
  end;
  
  TGreaterZeroFilterEnumerator = {$IFDEF FPC}specialize{$ENDIF} TFilterEnumerator<Integer,
    TIntegerList.TIterator, TGreaterZeroFunctor>;
  
var
  list : TIntegerList;
  enumerator : TGreaterZeroFilterEnumerator;
  filterFunctor : TGreaterZeroFunctor;
  
begin
  list := TIntegerList.Create;
  filterFunctor := TGreateZeroFunctor.Create;
  enumerator := TGreaterZeroFilterEnumerator.Create(list.FirstEntry, filterFunctor);
  
  FreeAndNil(enumerator);
  FreeAndNil(filterFunctor);
  FreeAndNil(list);
end;
```



### Iterate

It is possible to iterate for TFilterEnumerator values using `in` operator. Each value would present as [TFIlterEnumerator.TIterator](https://github.com/isemenkov/pascalutils/wiki/TFilterEnumerator#titerator) object.

```pascal
uses
  utils.enumerate;
  
type
  generic TFilterEnumerator<V; Iterator; Functor> = class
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
  
  TGreaterZeroFunctor = class({$IFDEF FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Boolean>)
  public
    function Call(AValue : Integer) : Boolean; override;
    begin
      Result := AValue > 0;
    end;
  end;
  
  TGreaterZeroFilterEnumerator = {$IFDEF FPC}specialize{$ENDIF} TFilterEnumerator<Integer,
    TIntegerList.TIterator, TGreaterZeroFunctor>;
  
var
  list : TIntegerList;
  enumerator : TGreaterZeroFilterEnumerator;
  filterFunctor : TGreaterZeroFunctor;
  iterator : TGreaterZeroFilterEnumerator.TIterator;
  
begin
  list := TIntegerList.Create;
  filterFunctor := TGreateZeroFunctor.Create;
  enumerator := TGreaterZeroFilterEnumerator.Create(list.FirstEntry, filterFunctor);
  for iterator in enumerator do
    ;
  
  FreeAndNil(enumerator);
  FreeAndNil(filterFunctor);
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
  
  TGreaterZeroFunctor = class({$IFDEF FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Boolean>)
  public
    function Call(AValue : Integer) : Boolean; override;
    begin
      Result := AValue > 0;
    end;
  end;
  
  TGreaterZeroFilterEnumerator = {$IFDEF FPC}specialize{$ENDIF} TFilterEnumerator<Integer,
    TIntegerList.TIterator, TGreaterZeroFunctor>;
  
var
  list : TIntegerList;
  enumerator : TGreaterZeroFilterEnumerator;
  filterFunctor : TGreaterZeroFunctor;
  iterator : TGreaterZeroFilterEnumerator.TIterator;
  
begin
  list := TIntegerList.Create;
  filterFunctor := TGreateZeroFunctor.Create;
  enumerator := TGreaterZeroFilterEnumerator.Create(list.FirstEntry, filterFunctor);
  
  iterator := enumerator.FirstEntry;
  while iterator.HasValue do
  begin
  
  	iterator := iterator.Next;
  end;
  
  
  FreeAndNil(enumerator);
  FreeAndNil(filterFunctor);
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
  
  TGreaterZeroFunctor = class({$IFDEF FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Boolean>)
  public
    function Call(AValue : Integer) : Boolean; override;
    begin
      Result := AValue > 0;
    end;
  end;
  
  TGreaterZeroFilterEnumerator = {$IFDEF FPC}specialize{$ENDIF} TFilterEnumerator<Integer,
    TIntegerList.TIterator, TGreaterZeroFunctor>;
  
var
  list : TIntegerList;
  enumerator : TGreaterZeroFilterEnumerator;
  filterFunctor : TGreaterZeroFunctor;
  iterator : TGreaterZeroFilterEnumerator.TIterator;
  
begin
  list := TIntegerList.Create;
  filterFunctor := TGreateZeroFunctor.Create;
  enumerator := TGreaterZeroFilterEnumerator.Create(list.FirstEntry, filterFunctor);
  for iterator in enumerator do
  begin
    if iterator.HasValue then
      ;
    
  end;
  
  FreeAndNil(enumerator);
  FreeAndNil(filterFunctor);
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
  
  TGreaterZeroFunctor = class({$IFDEF FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Boolean>)
  public
    function Call(AValue : Integer) : Boolean; override;
    begin
      Result := AValue > 0;
    end;
  end;
  
  TGreaterZeroFilterEnumerator = {$IFDEF FPC}specialize{$ENDIF} TFilterEnumerator<Integer,
    TIntegerList.TIterator, TGreaterZeroFunctor>;
  
var
  list : TIntegerList;
  enumerator : TGreaterZeroFilterEnumerator;
  filterFunctor : TGreaterZeroFunctor;
  iterator : TGreaterZeroFilterEnumerator.TIterator;
  
begin
  list := TIntegerList.Create;
  filterFunctor := TGreateZeroFunctor.Create;
  enumerator := TGreaterZeroFilterEnumerator.Create(list.FirstEntry, filterFunctor);
  for iterator in enumerator do
  begin
    
    if iterator.Next.HasValue then
      ;
  end;
  
  FreeAndNil(enumerator);
  FreeAndNil(filterFunctor);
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
  
  TGreaterZeroFunctor = class({$IFDEF FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Boolean>)
  public
    function Call(AValue : Integer) : Boolean; override;
    begin
      Result := AValue > 0;
    end;
  end;
  
  TGreaterZeroFilterEnumerator = {$IFDEF FPC}specialize{$ENDIF} TFilterEnumerator<Integer,
    TIntegerList.TIterator, TGreaterZeroFunctor>;
  
var
  list : TIntegerList;
  enumerator : TGreaterZeroFilterEnumerator;
  filterFunctor : TGreaterZeroFunctor;
  iterator : TGreaterZeroFilterEnumerator.TIterator;
  
begin
  list := TIntegerList.Create;
  filterFunctor := TGreateZeroFunctor.Create;
  enumerator := TGreaterZeroFilterEnumerator.Create(list.FirstEntry, filterFunctor);
  for iterator in enumerator do
  begin
    writeln(iterator.Value);
    
  end;
  
  FreeAndNil(enumerator);
  FreeAndNil(filterFunctor);
  FreeAndNil(list);
end;
```