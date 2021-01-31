### Table of contents

  * [About](#about)
  * [TOptionalValue](#toptionalvalue)
  * [Create](#create)
  * [Value](#value)

### About

Accumulate iterable object data using functor.

```pascal
uses
  utils.functional;
  
type
  generic TAccumulate<V; Iterator; Functor> = class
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

A new accumulate object can be created by call its constructor.

```pascal
constructor Create (AIterator : Iterator; AInitial : V);
```

`AIterator` is a [forward iterator](https://github.com/isemenkov/pascalutils/wiki/TForwardIterator) implemented object.

`AInitial` is initial accumulate value.

###### Example

```pascal
uses
  container.list, utils.functor, utils.functional;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  
  TSumFunctor = class({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Integer, Integer>)
  public
    function Call(AValue1, AValue2 : Integer) : Integer; override;
    begin
      Result := AValue1 + AValue2;
    end;
  end;
  
  TIntegerSumAccumulate = {$IFDEF FPC}specialize{$ENDIF} TAccumulate<Integer, 
    TIntegerList.TIterator, TSumFunctor>;

var
  list : TIntegerList;
  accumalate : TIntegerSumAccumulate;
  
begin
  list := TIntegerList.Create;
  accumulate := TIntegerSumAccumulate.Create(list.FirstEntry, 0);
    
  FreeAndNil(accumulate);
  FreeAndNil(list);
end;
```



### Value

To get value use Value property.

```pascal
property Value : V;
```

###### Example

```pascal
uses
  container.list, utils.functor, utils.functional;
  
type
  TIntegerList = {$IFDEF FPC}specialize{$ENDIF} TList<Integer, TCompareFunctorInteger>;
  
  TSumFunctor = class({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Integer, Integer>)
  public
    function Call(AValue1, AValue2 : Integer) : Integer; override;
    begin
      Result := AValue1 + AValue2;
    end;
  end;
  
  TIntegerSumAccumulate = {$IFDEF FPC}specialize{$ENDIF} TAccumulate<Integer, 
    TIntegerList.TIterator, TSumFunctor>;

var
  list : TIntegerList;
  accumalate : TIntegerSumAccumulate;
  
begin
  list := TIntegerList.Create;
  accumulate := TIntegerSumAccumulate.Create(list.FirstEntry, 0);
  writeln(accumulate.Value);  
    
  FreeAndNil(accumulate);
  FreeAndNil(list);
end;
```