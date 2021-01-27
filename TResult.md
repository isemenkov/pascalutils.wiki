### Table of contents

  * [About](#about)
  * [Create](#create)
      * [CreateValue](#createvalue)
      * [CreateError](#createerror)
  * [IsOk](#isok)
  * [IsErr](#iserr)
  * [Value](#value)
      * [TValueNotExistsException](#tvaluenotexstsexception)
  * [Error](#error)
      * [TErrorNotExistsException](#terrornotexistsexception)

### About

TResult contains value or error type like in GO or [Rust](https://doc.rust-lang.org/std/result/) languages. It is exists specialized [TVoidResult](https://github.com/isemenkov/pascalutils/wiki/TVoidResult) type which no have value.

```pascal
uses
  utils.result;
  
type
  generic TResult<T, E> = class
```



### Create

A new result type can be created by using one of constructors.

#### CreateValue

Create new result contains value.

```pascal
constructor CreateValue (AValue : V);
```

###### Example

```pascal
uses
  utils.result;
  
type
  TIntResult = {$IFDEF FPC}type specialize{$ENDIF} TResult<Integer, String>;

var
  res : TIntResult;
  
begin
  res := TIntResult.CreateValue(12);
  
  FreeAndNil(res);
end;
```

#### CreateError

Create new result contains error.

```pascal
constructor CreateError (AError : E);
```

###### Example

```pascal
uses
  utils.result;
  
type
  TIntResult = {$IFDEF FPC}type specialize{$ENDIF} TResult<Integer, String>;

var
  res : TIntResult;
  
begin
  res := TIntResult.CreateError('something wrong');
  
  FreeAndNil(res);
end;
```



### IsOk

Return true if result contains value.

```pascal
function IsOk : Boolean;
```

###### Example

```pascal
uses
  utils.result;
  
type
  TIntResult = {$IFDEF FPC}type specialize{$ENDIF} TResult<Integer, String>;

var
  res : TIntResult;
  
begin
  res := TIntResult.CreateValue(12);
  if res.IsOk then
    ;
  
  FreeAndNil(res);
end;
```



### IsErr

Return true if result contains error.

```pascal
function IsErr : Boolean;
```

###### Example

```pascal
uses
  utils.result;
  
type
  TIntResult = {$IFDEF FPC}type specialize{$ENDIF} TResult<Integer, String>;

var
  res : TIntResult;
  
begin
  res := TIntResult.CreateError('something wrong');
  if res.IsErr then
    ;
  
  FreeAndNil(res);
end;
```



### Value

Return value if not exists raise [TValueNotExistsException](#tvaluenotexistsexception).

```pascal
function Value : V;
```

#### TValueNotExistsException

Raised when trying to get a value that does not exist.

```pascal
TValueNotExistsException = class(Exception)
```

###### Example

```pascal
uses
  utils.result;
  
type
  TIntResult = {$IFDEF FPC}type specialize{$ENDIF} TResult<Integer, String>;

var
  res : TIntResult;
  
begin
  res := TIntResult.CreateValue(12);
  writeln(res.Value);
  
  FreeAndNil(res);
end;
```



### Error

Return error if not exists raise [TErrorNotExistsException](#terrornotexistsexception).

```pascal
function Error : E;
```

#### TErrorNotExistsException

Raised when trying to get a error that does not exist.

```pascal
TErrorNotExistsException = class(Exception)
```

###### Example

```pascal
uses
  utils.result;
  
type
  TIntResult = {$IFDEF FPC}type specialize{$ENDIF} TResult<Integer, String>;

var
  res : TIntResult;
  
begin
  res := TIntResult.CreateError('something wrong');
  writeln(res.Error);
  
  FreeAndNil(res);
end;
```

