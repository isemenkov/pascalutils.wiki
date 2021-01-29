### Table of contents

  * [About](#about)
  * [Create](#create)
  * [First](#first)
  * [Second](#second)

### About

TPair is a class template that provides a way to store two different objects as a single unit. A pair is a specific case of a [TTuple](https://github.com/isemenkov/pascalutils/wiki/TTuple) with two elements.

```pascal
uses
  utils.pair;
  
type
  generic TPair<T1, T2> = class
  type
    TSelfPair = {$IFDEF FPC}specialize{$ENDIF} TPair<T1, T2>;
  end;
```



### Create

A new pair can be created by using one of constructors.

```pascal
constructor Create;
constructor Create (AFirst : T1; ASecond : T2);
constructor Create (APair : TSelfPair);
```

###### Example

```pascal
uses
  utils.pair;
  
type
  TIntStrPair = {$IFDEF FPC}specialize{$ENDIF} TPair<Integer, String>;
  
var
  pair : TIntStrPair;
  
begin
  pair := TIntStrPair.Create;
  
  FreeAndNil(pair);
end;
```



### First

Get/set first pair value.

```pascal
property First : T1;
```

###### Example

```pascal
uses
  utils.pair;
  
type
  TIntStrPair = {$IFDEF FPC}specialize{$ENDIF} TPair<Integer, String>;
  
var
  pair : TIntStrPair;
  
begin
  pair := TIntStrPair.Create;
  pair.First := 5;
  writeln(pair.First);
  
  FreeAndNil(pair);
end;
```



### Second

Get/set second pair value.

```pasca;
property Second : T2;
```

###### Example

```pascal
uses
  utils.pair;
  
type
  TIntStrPair = {$IFDEF FPC}specialize{$ENDIF} TPair<Integer, String>;
  
var
  pair : TIntStrPair;
  
begin
  pair := TIntStrPair.Create;
  pair.Second := 'some value';
  writeln(pair.Second);
  
  FreeAndNil(pair);
end;
```

