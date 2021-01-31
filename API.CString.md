### Table of contents

- [About](#about)
- [Create](#create)
- [ToString](#tostring)
- [ToPAnsiString](#topansistring)
- [ToUniquePAnsiString](#touniquepansistring)
- [Length](#length)

### About

API.CString is a wrapper around C language API cstring `char *` value.  

```pascal
uses
  utils.api.cstring;
  
type
  API = class
  type
    CString = class
  end;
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
function ToUniquePAnsiChar : PAnsiChar;
```

###### Example

```pascal
uses
  utils.api.cstring;
  
var
  str : API.CString;
  
begin
  str := API.CString.Create('some string value');
  writeln(str.ToUniquePAnsiString);
  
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