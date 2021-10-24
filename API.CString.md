### Table of contents

- [About](#about)
- [PAnsiStringWrapper](#pansistringwrapper)
  - [Value](#value)
  - [Length](#length)
- [Create](#create)
- [ToString](#tostring)
- [ToPAnsiChar](#topansichar)
- [ToUniquePAnsiChar](#touniquepansichar)
- [Length](#length)

### About

[API.CString](https://github.com/isemenkov/pascalutils/blob/master/source/utils.api.cstring.pas) is a wrapper around C language API cstring `char *` value.  

```pascal
uses
  utils.api.cstring;
  
type
  API = class
  type
    CString = class
  end;
```



### PAnsiStringWrapper

[PAnsiStringWrapper](https://github.com/isemenkov/pascalutils/blob/master/source/utils.api.cstring.pas) class is a thin wrapper around PAnsiChar which delete allocated memory on destructor.

```pascal
uses
  utils.api.cstring;
  
type
  API = class
  type
    PAnsiStringWrapper = class
  end;  
```

#### Value

Return stored in wrapper PAnsiChar value.

```pascal
property Value : PAnsiChar;
```

#### Length

Return stored in wrapper string length.

```pascal
property Length : Cardinal;
```



### Create

A new wrapper can be created by call its constructor.

Create a empty string.

```pascal
constructor Create;
```

###### Example

```pascal
uses
  utils.api.cstring;
  
var
  str : API.CString;
  
begin
  str := API.CString.Create;
  
  FreeAndNil(str);
end;
```

Create new string by pascal `string` type.

```pascal
constructor Create (AString : String);
```

###### Example

```pascal
uses
  utils.api.cstring;
  
var
  str : API.CString;
  
begin
  str := API.CString.Create('some string value');
  
  FreeAndNil(str);
end;
```

Create new string by `PAnsiChar` type.

```pascal
constructor Create (AString : PAnsiChar);
```

###### Example

```pascal
uses
  utils.api.cstring;
  
var
  str : API.CString;
  
begin
  str := API.CString.Create(PAnsiChar('some string value'));
  
  FreeAndNil(str);
end;
```



### ToString

Convert stored value to correct pascal `string` value.

```pascal
function ToString : String;
```

###### Example

```pascal
uses
  utils.api.cstring;
  
var
  str : API.CString;
  
begin
  str := API.CString.Create('some string value');
  writeln(str.ToString);
  
  FreeAndNil(str);
end;
```



### ToPAnsiChar

Convert stored value to correct `PAnsiChar` value.

```pascal
function ToPAnsiChar : PAnsiChar;
```

###### Example

```pascal
uses
  utils.api.cstring;
  
var
  str : API.CString;
  
begin
  str := API.CString.Create('some string value');
  writeln(str.ToPAnsiString);
  
  FreeAndNil(str);
end;
```



### ToUniquePAnsiChar

Allocate memory for new string and convert stored value to correct `PAnsiChar` value.

```pascal
function ToUniquePAnsiChar : PAnsiStringWrapper;
```

###### Example

```pascal
uses
  utils.api.cstring;
  
var
  str : API.CString;
  
begin
  str := API.CString.Create('some string value');
  writeln(str.ToUniquePAnsiString.Value);
  
  FreeAndNil(str);
end;
```



### Length

Return stored string value length.

```pascal
function Length : Integer;
```

###### Example

```pascal
uses
  utils.api.cstring;
  
var
  str : API.CString;
  
begin
  str := API.CString.Create('some string value');
  writeln(str.Length);
  
  FreeAndNil(str);
end;
```