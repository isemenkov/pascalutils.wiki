### Table of contents

  * [About](#about)
  * [TOptionalValue](#toptionalvalue)
  * [Create](#create)
  * [Push](#push)
  * [Pop](#pop)
  * [Count](#count)
  * [Iterate](#iterate)
      * [FirstEntry](#firstentry)
      * [TIterator](#titerator)
          * [HasValue](#hasvalue)
          * [Next](#next)
          * [Value](#value)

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

It is possible to iterate for TArrayErrorsStack values using `in` operator. Each value would present as [TArrayErrorsStack.TIterator](#titerator) object.

```pascal
uses
  utils.errorsstack;
  
type
  generic TArrayErrorsStack<T> = class
  type
    TIterator = class({$IFDEF FPC}specialize{$ENDIF} TForwardIterator<T, TIterator>)
  end;
```

[TForwardIterator](https://github.com/isemenkov/pascalutils/blob/master/source/utils.enumerate.pas) is a abstract class which provide interface for iterable object that can moves to forward side.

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

#### FirstEntry

Retrive the iterator for first entry in an array errors stack.

```pascal
function FirstEntry : TIterator;
```

###### Example

```pascal
uses
  utils.errorsstack;
  
type
  TErrors = {$IFDEF FPC}specialize{$ENDIF} TArrayErrorsStack<Integer>;

var
  errors : TErrors;
  iterator : TErrors.TIterator;
  
begin
  errors := TErrors.Create;
  iterator := errors.FirstEntry;

  FreeAndNil(errors);
end;
```



### TIterator

#### HasValue

Return true if iterator has correct value.

```pascal
function HasValue : Boolean;
```

###### Example

```pascal
uses
  utils.errorsstack;
  
type
  TErrors = {$IFDEF FPC}specialize{$ENDIF} TArrayErrorsStack<Integer>;

var
  errors : TErrors;
  iterator : TErrors.TIterator;
  
begin
  errors := TErrors.Create;
  iterator := errors.FirstEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Next;
  end;

  FreeAndNil(errors);
end;
```

#### Next

Retrieve the iterator for next entry in an array errors stack.

```pascal
function Next : TIterator;
```

###### Example

```pascal
uses
  utils.errorsstack;
  
type
  TErrors = {$IFDEF FPC}specialize{$ENDIF} TArrayErrorsStack<Integer>;

var
  errors : TErrors;
  iterator : TErrors.TIterator;
  
begin
  errors := TErrors.Create;
  iterator := errors.FirstEntry;
  while iterator.HasValue do
  begin
  
    iterator := iterator.Next;
  end;

  FreeAndNil(errors);
end;
```

#### Value

To get value use Value property.

```pascal
property Value : {$IFNDEF USE_OPTIONAL}V{$ELSE}TOptionalValue{$ENDIF};
```

If iterator not have correct value returns empty [TOptionalValue](#toptionalvalue) or raise EErrorNotExists.

###### Example

````pascal
uses
  utils.errorsstack;
  
type
  TErrors = {$IFDEF FPC}specialize{$ENDIF} TArrayErrorsStack<Integer>;

var
  errors : TErrors;
  iterator : TErrors.TIterator;
  
begin
  errors := TErrors.Create;
  iterator := errors.FirstEntry;
  while iterator.HasValue do
  begin
  	writeln(iterator.Value);
    iterator := iterator.Next;
  end;

  FreeAndNil(errors);
end;
````

