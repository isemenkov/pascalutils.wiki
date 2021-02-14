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

Map applying the given functor to each item of a given iterable object.

```pascal
uses
  utils.functional;
  
type
  generic TMap<V; Iterator; Functor> = class
```

`Iterator` is a [forward iterator](https://github.com/isemenkov/pascalutils/wiki/TForwardIterator) implemented object.

`Functor` is a [unary functor](https://github.com/isemenkov/pascalutils/wiki/TUnaryFunctor) which applying to elements.



### TOptionalValue

If macro `{$USE_OPTIONAL}` is defined, then all methods return a [TOptionalValue](https://github.com/isemenkov/pascalutils/blob/master/source/utils.optional.pas) wrapper, otherwise V. 

```pascal
uses
  utils.optional;

type
  TOptionalValue = {$IFDEF FPC}specialize{$ENDIF} TOptional<V>;
```



### Create

A new map object can be created by call its constructor.

```pascal
constructor Create (AIterator : Iterator; AFunctor : Functor);
```

`AIterator` is a [forward iterator](https://github.com/isemenkov/pascalutils/wiki/TForwardIterator) implemented object.

`AFunctor` is unary functor which applying to elements.

###### Example

```pascal
uses
  container.list, utils.functor, utils.functional;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  
  TPow2Functor = class({$IFDE FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Integer>)
  public
    function Call(AValue : Integer) : Integer; override;
    begin
      Result := AValue * AValue;
    end;
  end;
  
  TPowMap = {$IFDEF FPC}specialize{$ENDIF} TMap<Integer, TIntegerList.TIterator, TPow2Functor>;
  
var
  list : TIntegerList;
  functor : TPow2Functor;
  map : TPowMap;
  
  
begin
  list := TIntegerList.Create;
  functor := TPow2Functor.Create;
  map := TPowMap.Create(list.FirstEntry, functor);
  
  FreeAndNil(map);
  FreeAndNil(functor);
  FreeAndNil(list);
end;
```



### Iterate

It is possible to iterate for TMap values using `in` operator. Each value would present as [TMap.TIterator](https://github.com/isemenkov/pascalutils/wiki/TMap#titerator) object.

```pascal
uses
  utils.functional;
  
type
  generic TMap<V; Iterator> = class
  type
    TIterator = class
  end;
```

###### Example

```pascal
uses
  container.list, utils.functor, utils.functional;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  
  TPow2Functor = class({$IFDE FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Integer>)
  public
    function Call(AValue : Integer) : Integer; override;
    begin
      Result := AValue * AValue;
    end;
  end;
  
  TPowMap = {$IFDEF FPC}specialize{$ENDIF} TMap<Integer, TIntegerList.TIterator, TPow2Functor>;
  
var
  list : TIntegerList;
  functor : TPow2Functor;
  map : TPowMap;
  iterator : TPowMap.TIterator;
  
begin
  list := TIntegerList.Create;
  functor := TPow2Functor.Create;
  map := TPowMap.Create(list.FirstEntry, functor);
  for iterator in map do
    ;
  
  FreeAndNil(map);
  FreeAndNil(functor);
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
  container.list, utils.functor, utils.functional;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  
  TPow2Functor = class({$IFDE FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Integer>)
  public
    function Call(AValue : Integer) : Integer; override;
    begin
      Result := AValue * AValue;
    end;
  end;
  
  TPowMap = {$IFDEF FPC}specialize{$ENDIF} TMap<Integer, TIntegerList.TIterator, TPow2Functor>;
  
var
  list : TIntegerList;
  functor : TPow2Functor;
  map : TPowMap;
  iterator : TPowMap.TIterator;
  
begin
  list := TIntegerList.Create;
  functor := TPow2Functor.Create;
  map := TPowMap.Create(list.FirstEntry, functor);
  
  iterator := map.FirstEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Next;
  end;
  
  FreeAndNil(map);
  FreeAndNil(functor);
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
  container.list, utils.functor, utils.functional;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  
  TPow2Functor = class({$IFDE FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Integer>)
  public
    function Call(AValue : Integer) : Integer; override;
    begin
      Result := AValue * AValue;
    end;
  end;
  
  TPowMap = {$IFDEF FPC}specialize{$ENDIF} TMap<Integer, TIntegerList.TIterator, TPow2Functor>;
  
var
  list : TIntegerList;
  functor : TPow2Functor;
  map : TPowMap;
  iterator : TPowMap.TIterator;
  
begin
  list := TIntegerList.Create;
  functor := TPow2Functor.Create;
  map := TPowMap.Create(list.FirstEntry, functor);
  for iterator in map do
  begin
    if iterator.HasValue then
      ;
      
  end;
  
  FreeAndNil(map);
  FreeAndNil(functor);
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
  container.list, utils.functor, utils.functional;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  
  TPow2Functor = class({$IFDE FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Integer>)
  public
    function Call(AValue : Integer) : Integer; override;
    begin
      Result := AValue * AValue;
    end;
  end;
  
  TPowMap = {$IFDEF FPC}specialize{$ENDIF} TMap<Integer, TIntegerList.TIterator, TPow2Functor>;
  
var
  list : TIntegerList;
  functor : TPow2Functor;
  map : TPowMap;
  iterator : TPowMap.TIterator;
  
begin
  list := TIntegerList.Create;
  functor := TPow2Functor.Create;
  map := TPowMap.Create(list.FirstEntry, functor);
  for iterator in map do
  begin
    
    if iterator.Next.HasValue then
      ;
  end;
  
  FreeAndNil(map);
  FreeAndNil(functor);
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
  container.list, utils.functor, utils.functional;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  
  TPow2Functor = class({$IFDE FPC}specialize{$ENDIF} TUnaryFunctor<Integer, Integer>)
  public
    function Call(AValue : Integer) : Integer; override;
    begin
      Result := AValue * AValue;
    end;
  end;
  
  TPowMap = {$IFDEF FPC}specialize{$ENDIF} TMap<Integer, TIntegerList.TIterator, TPow2Functor>;
  
var
  list : TIntegerList;
  functor : TPow2Functor;
  map : TPowMap;
  iterator : TPowMap.TIterator;
  
begin
  list := TIntegerList.Create;
  functor := TPow2Functor.Create;
  map := TPowMap.Create(list.FirstEntry, functor);
  for iterator in map do
  begin
    writeln(iterator.Value);
      
  end;
  
  FreeAndNil(map);
  FreeAndNil(functor);
  FreeAndNil(list);
end;
```