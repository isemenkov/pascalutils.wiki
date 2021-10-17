### Table of contents

  * [About](#about)
      * [TAnyValue](#tanyvalue)
      * [TAny](#tany)
  * [Create](#create)
  * [Value](#value)

### About

The class `TAny` describes a type-safe container for single value.

#### TAnyValue

`TAnyValue` is a wrapper for custom type.

```pascal
uses
  utils.any;
  
type
  TAnyValue = class
  end;
```

#### TAny

```pascal
uses
  utils.any;
  
type
  {$IFDEF FPC}generic{$ENDIF} TAny<T> = class(TAnyValue)
  end;
```



### Create

A new any value can be created by call its constructor.

```pascal
constructor Create (AValue : T);
```

###### Example

```pascal
uses
  utils.any;
  
type
  TInteger = {$IFDEF FPC}specialize{$ENDIF} TAny<Integer>;

var
  value : TAnyValue;
  
begin
  value := TInteger.Create(5);
  
  FreeAndNil(value);
end;
```



### Value

Return any value.

```pascal
property Value : T;
```

###### Example

```pascal
uses
  utils.any;
  
type
  TInteger = {$IFDEF FPC}specialize{$ENDIF} TAny<Integer>;

var
  value : TAnyValue;
  
begin
  value := TInteger.Create(5);
  writeln(TInteger(value).Value);

  FreeAndNil(value);
end;
```