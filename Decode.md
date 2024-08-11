O processo de **decodificação** do formato Base64, é o processo inverso da codificação, é a conversão da string Base64 de volta para os dados binários originais.

## Uso da biblioteca

```pascal
Uses
  Base64Lib;
```
#### Base64 >> Texto

```pascal
var
  lDecode: IDecodeParse;
  lText: string;
  lSize: Int64;
  lMD5: string;
begin
  lDecode := TBase64Lib
    .Build
      .Decode
        .Text('QmFzZTY0TGli');

  if not Assigned(lDecode) then
    Exit;

  lText := lDecode.AsString;
  lSize := lDecode.Size;
  lMD5 := lDecode.MD5;
end;
```
#### Base64 >> Stream

```pascal
var
  lBase64Stream: TStringStream;
  lResultStream: TStringStream;
  lDecode: IDecodeParse;
  lSize: Int64;
  lMD5: string;
begin
  lBase64Stream := TStringStream.Create('QmFzZTY0TGli', TEncoding.UTF8);

  lDecode := TBase64Lib
    .Build
      .Decode
        .Stream(lBase64Stream, True);

  if not Assigned(lDecode) then
    Exit;

  lResultStream := TStringStream.Create('', TEncoding.UTF8);
  lResultStream.CopyFrom(lDecode.AsStream);

  lSize := lDecode.Size;
  lMD5 := lDecode.MD5;
end;
```