### Table of contents

  * [About](#about)
  * [Create](#create)
    * [CreateValue](#createvalue)
    * [CreateError](#createerror)
  * [IsOk](#isok)
  * [IsErr](#iserr)
  * [Error](#error)
    * [TErrorNotExistsException](#terrornotexistsexception)

### About

TVoidResult contains Ok flag or error type like in GO or [Rust](https://doc.rust-lang.org/std/result/) languages. It is a specialized [TResult](https://github.com/isemenkov/pascalutils/wiki/TResult) type with no value.

```pascal
uses
  utils.result;
  
type
  generic TVoidResult<E> = class
```



### Create

A new void result type can be created by using one of constructors.

#### CreateValue

Create new result contains Ok.

```pascal
constructor CreateValue;
```

###### Example

```pascal
uses
  utils.result;
  
type
  TSomeResult = {$IFDEF FPC}type specialize{$ENDIF} TVoidResult<String>;

var
  res : TSomeResult;
  
begin
  res := TSomeResult.CreateValue;
  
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
  TSomeResult = {$IFDEF FPC}type specialize{$ENDIF} TVoidResult<String>;

var
  res : TSomeResult;
  
begin
  res := TSomeResult.CreateError('something wrong');
  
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
  TSomeResult = {$IFDEF FPC}type specialize{$ENDIF} TVoidResult<String>;

var
  res : TSomeResult;
  
begin
  res := TSomeResult.CreateValue;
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
  TSomeResult = {$IFDEF FPC}type specialize{$ENDIF} TVoidResult<String>;

var
  res : TSomeResult;
  
begin
  res := TSomeResult.CreateError('something wrong');
  if res.IsErr then
    ;
  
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
  TSomeResult = {$IFDEF FPC}type specialize{$ENDIF} TVoidResult<String>;

var
  res : TSomeResult;
  
begin
  res := TSomeResult.CreateError('something wrong');
  writeln(res.Error);
  
  FreeAndNil(res);
end;
```

