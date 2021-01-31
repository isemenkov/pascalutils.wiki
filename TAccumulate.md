### Table of contents

  * [About](#about)
  * [TOptionalValue](#toptionalvalue)
  * [Create](#create)
  * [Value](#value)
  * [Default addition functors](#default-addition-functors)
      * [TAdditionByteFunctor](#tadditionbytefunctor)
      * [TAdditionShortIntFunctor](#tadditionshortintfunctor)
      * [TAdditionWordFunctor](#tadditionwordfunctor)
      * [TAdditionSmallIntFunctor](#tadditionsmallintfunctor)
      * [TAdditionIntegerFunctor](#tadditionintegerfunctor)
      * [TAdditionDWordFunctor](#tadditiondwordfunctor)
      * [TAdditionCardinalFunctor](#tadditioncardinalfunctor)
      * [TAdditionLongWordFunctor](#tadditionlongwordfunctor)
      * [TAdditionLongIntFunctor](#tadditionlongintfunctor)
      * [TAdditionQWordFunctor](#tadditionqwordfunctor)
      * [TAdditionInt64Functor](#tadditionint64functor)
      * [TAdditionSingleFunctor](#tadditionsinglefunctor)
      * [TAdditionRealFunctor](#tadditionrealfunctor)
      * [TAdditionDoubleFunctor](#tadditiondoublefunctor)
      * [TAdditionExtendedFunctor](#tadditionextendedfunctor)
      * [TAdditionCurrencyFunctor](#tadditioncurrencyfunctor)
      * [TAdditionStringFunctor](#tadditionstringfunctor)
      * [TAdditionWideStringFunctor](#tadditionwidestringfunctor)
  * [Default multiplication functors](#default-multiplication-functors)
      * [TMultiplicationByteFunctor](#tmultiplicationbytefunctor)
      * [TMultiplicationShortIntFunctor](#tmultiplicationshortintfunctor)
      * [TMultiplicationWordFunctor](#tmultiplicationwordfunctor)
      * [TMultiplicationSmallIntFunctor](#tmultiplicationsmallintfunctor)
      * [TMultiplicationIntegerFunctor](#tmultiplicationintegerfunctor)
      * [TMultiplicationDWordFunctor]((#tmultiplicationdwordfunctor))
      * [TMultiplicationCardinalFunctor](#tmultiplicationcardinalfunctor)
      * [TMultiplicationLongWordFunctor](#tmultiplicationlongwordfunctor)
      * [TMultiplicationLongIntFunctor](#tmultiplicationlongintfunctor)
      * [TMultiplicationQWordFunctor](#tmultiplicationqwordfunctor)
      * [TMultiplicationInt64Functor](#tmultiplicationint64functor)
      * [TMultiplicationSingleFunctor](#tmultiplicationsinglefunctor)
      * [TMultiplicationRealFunctor](#tmultiplicationrealfunctor)
      * [TMultiplicationDoubleFunctor](#tmultiplicationdoublefunctor)
      * [TMultiplicationExtendedFunctor](#tmultiplicationextendedfunctor)
      * [TMultiplicationCurrencyFunctor](#tmultiplicationcurrencyfunctor)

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



### Default addition functors

There are defined some default addition functors.

#### TAdditionByteFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionByteFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Byte, Byte>)
```

#### TAdditionShortIntFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionByteFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<ShortInt, ShortInt>)
```

#### TAdditionWordFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionWordFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Word, Word>)
```

#### TAdditionSmallIntFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionSmallIntFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<SmallInt, SmallInt>)
```

#### TAdditionIntegerFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionIntegerFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Integer, Integer>)
```

#### TAdditionDWordFunctor

This functor available for FreePascal compiler only!

```pascal
uses
  utils.functional;
  
type
  TAdditionDWordFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<DWord, DWord>)
```

#### TAdditionCardinalFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionCardinalFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Cardinal, Cardinal>)
```

#### TAdditionLongWordFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionLongWordFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<LongWord, LongWord>)
```

#### TAdditionLongIntFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionLongIntFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<LongInt, LongInt>)
```

#### TAdditionQWordFunctor

This functor available for FreePascal compiler only!

```pascal
uses
  utils.functional;
  
type
  TAdditionQWordFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<QWord, QWord>)
```

#### TAdditionInt64Functor

```pascal
uses
  utils.functional;
  
type
  TAdditionInt64Functor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Int64, Int64>)
```

#### TAdditionSingleFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionSingleFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Single, Single>)
```

#### TAdditionRealFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionRealFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Real, Real>)
```

#### TAdditionDoubleFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionDoubleFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Double, Double>)
```

#### TAdditionExtendedFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionExtendedFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Extended, Extended>)
```

#### TAdditionCurrencyFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionCurrencyFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Currency, Currency>)
```

#### TAdditionStringFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionStringFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<String, String>)
```

#### TAdditionWideStringFunctor

```pascal
uses
  utils.functional;
  
type
  TAdditionWideStringFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<WideString, WideString>)
```



### Default multiplication functors

There are defined some default multiplication functors.

#### TMultiplicationByteFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationByteFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Byte, Byte>)
```

#### TMultiplicationShortIntFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationShortIntFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<ShortInt, ShortInt>)
```

#### TMultiplicationWordFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationWordFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Word, Word>)
```

#### TMultiplicationSmallIntFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationSmallIntFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<SmallInt, SmallInt>)
```

#### TMultiplicationIntegerFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationIntegerFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Integer, Integer>)
```

#### TMultiplicationDWordFunctor

This functor available for FreePascal compiler only!

```pascal
uses
  utils.functional;
  
type
  TMultiplicationDWordFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<DWord, DWord>)
```

#### TMultiplicationCardinalFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationCardinalFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Cardinal, Cardinal>)
```

#### TMultiplicationLongWordFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationLongWordFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<LongWord, LongWord>)
```

#### TMultiplicationLongIntFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationLongIntFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<LongInt, LongInt>)
```

#### TMultiplicationQWordFunctor

This functor available for FreePascal compiler only!

```pascal
uses
  utils.functional;
  
type
  TMultiplicationQWordFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<QWord, QWord>)
```

#### TMultiplicationInt64Functor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationInt64Functor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Int64, Int64>)
```

#### TMultiplicationSingleFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationSingleFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Single, Single>)
```

#### TMultiplicationRealFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationRealFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Real, Real>)
```

#### TMultiplicationDoubleFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationDoubleFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Double, Double>)
```

#### TMultiplicationExtendedFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationExtendedFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Extended, Extended>)
```

#### TMultiplicationCurrencyFunctor

```pascal
uses
  utils.functional;
  
type
  TMultiplicationCurrencyFunctor = class
    ({$IFDEF FPC}specialize{$ENDIF} TBinaryFunctor<Currency, Currency>)
```