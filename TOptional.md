### Table of contents

  * [About](#about)
  * [Create](#create)
  * [IsSome](#issome)
  * [Unwrap](#unwrap)
      * [TNoneValueException](#tnonevalueexception)

### About

TOptional class type can contains some value or none, like in [Rust](https://doc.rust-lang.org/std/option/) language.

```pascal
uses
  utils.optional;
  
type
  generic TOptional<T> = class
```



### Create

A new optional value can be created by call its constructor.

Use the following constructor to create a new TOptional of type None.

```pascal
constructor Create;
```

###### Example

```pascal
uses
  utils.optional;
  
type
  TIntOptional = {$IFDEF FPC}type specialize{$ENDIF} TOptional<Integer>;

var
  intOpt : TIntOptional;
  
begin
  intOpt := TIntOptional.Create;

  FreeAndNil(intOpt);
end;
```

Use the following constructor to create a new TOptional with a value.

```pascal
 constructor Create (AValue : T);
```

###### Example

```pascal
uses
  utils.optional;
  
type
  TIntOptional = {$IFDEF FPC}type specialize{$ENDIF} TOptional<Integer>;

var
  intOpt : TIntOptional;
  
begin
  intOpt := TIntOptional.Create(12);

  FreeAndNil(intOpt);
end;
```



### IsSome

 Checking if optional contains value.

```pascal
function IsSome : Boolean;
```

###### Example

```pascal
uses
  utils.optional;
  
type
  TIntOptional = {$IFDEF FPC}type specialize{$ENDIF} TOptional<Integer>;

var
  intOpt : TIntOptional;
  
begin
  intOpt := TIntOptional.Create;
  if intOpt.IsSome then
    ;

  FreeAndNil(intOpt);
end;
```



### Unwrap

Return stored value or raise [TNoneValueException](#tnonevalueexception) exeption if none.

```pascal
function Unwrap : T;
```

#### TNoneValueException

Raised when trying to get a value that does not exist.

```pascal
uses
  utils.optional;

type
  TNoneValueException = class(Exception)
```

###### Example

```pascal
uses
  utils.optional;
  
type
  TIntOptional = {$IFDEF FPC}type specialize{$ENDIF} TOptional<Integer>;

var
  intOpt : TIntOptional;
  
begin
  intOpt := TIntOptional.Create;
  writeln(intOpt.Unwrap);

  FreeAndNil(intOpt);
end;
```

