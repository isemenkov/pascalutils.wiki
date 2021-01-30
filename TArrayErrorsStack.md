### Table of contents

  * [About](#about)
  * [TOptionalValue](#toptionalvalue)
  * [Create](#create)
  * [Push](#push)
  * [Pop](#pop)
  * [Count](#count)
  * [Iterate](#iterate)

### About

TArrayErrorsStack is generic stack over array of T which contains errors codes.

```pascal
uses
  utils.errorsstack;
  
type
  generic TArrayErrorsStack<T> = class
```



### TOptionalValue

If macro `{$USE_OPTIONAL}` is defined, then all methods return a [TOptionalValue](https://github.com/isemenkov/pascalutils/blob/master/source/utils.optional.pas) wrapper, otherwise T. 

```pascal
uses
  utils.optional;

type
  TOptionalValue = {$IFDEF FPC}specialize{$ENDIF} TOptional<T>;
```

For non-existent values, returns a empty TOptionalValue if defined or an EErrorNotExists is thrown.

```pascal
type
  {$IFNDEF USE_OPTIONAL}
  EErrorNotExists = class(Exception);
  {$ENDIF}
```



### Create

A new array error stack can be created by call its constructor.

```pascal
constructor Create;
```

###### Example

```pascal
uses
  utils.errorsstack;
  
type
  TErrors = {$IFDEF FPC}specialize{$ENDIF} TArrayErrorsStack<Integer>;

var
  errors : TErrors;
  
begin
  errors := TErrors.Create;

  FreeAndNil(errors);
end;
```



### Push

Push error to stack.

```pascal
procedure Push (AError : T);
```

###### Example

```pascal
uses
  utils.errorsstack;
  
type
  TErrors = {$IFDEF FPC}specialize{$ENDIF} TArrayErrorsStack<Integer>;

const
  SOMETHING_WRONG = 1;

var
  errors : TErrors;
  
begin
  errors := TErrors.Create;
  errors.Push(SOMETHING_WRONG);

  FreeAndNil(errors);
end;
```



### Pop

Return top error and remove it from stack. 

```pascal
function Pop : {$IFNDEF USE_OPTIONAL}T{$ELSE}TOptionalError{$ENDIF};
```

If errors stack not contains values then returns empty [TOptionalValue](#toptionalvalue) or raise EErrorNotExists.

###### Example

```pascal
uses
  utils.errorsstack;
  
type
  TErrors = {$IFDEF FPC}specialize{$ENDIF} TArrayErrorsStack<Integer>;

var
  errors : TErrors;
  
begin
  errors := TErrors.Create;
  writeln(errors.Pop);

  FreeAndNil(errors);
end;
```



### Count

Return stack count elements.

```pascal
function Count : LongInt;
```

###### Example

```pascal
uses
  utils.errorsstack;
  
type
  TErrors = {$IFDEF FPC}specialize{$ENDIF} TArrayErrorsStack<Integer>;

var
  errors : TErrors;
  
begin
  errors := TErrors.Create;
  writeln(errors.Count);

  FreeAndNil(errors);
end;
```



### Iterate

It is possible to iterate for TArrayErrorsStack values using `in` operator. Each value would present as T.

###### Example

```pascal
uses
  utils.errorsstack;
  
type
  TErrors = {$IFDEF FPC}specialize{$ENDIF} TArrayErrorsStack<Integer>;

var
  errors : TErrors;
  value : Integer;
  
begin
  errors := TErrors.Create;
  for value in errors do
    ;

  FreeAndNil(errors);
end;
```

