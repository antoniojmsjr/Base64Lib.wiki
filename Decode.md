O processo de **decodificação ** do formato Base64, é o processo inverso da codificação, é a consersão da string codificada em Base64 de volta para os dados binários originais.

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
  lTextSize: Int64;
  lTextMD5: string;
begin
  lDecode := TBase64Lib
    .Build
      .Decode
        .Text('QmFzZTY0TGli');

  if not Assigned(lDecode) then
    Exit;

  lText := lDecode.AsString;
  lTextSize := lDecode.Size;
  lTextMD5 := lDecode.MD5;
end;
```