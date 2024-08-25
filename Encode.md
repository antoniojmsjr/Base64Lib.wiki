O processo de **codificação** de dados para Base64 transforma dados (texto, imagem, arquivos e etc.) em uma sequência de caracteres **ASCII**, que pode ser transmitido ou armazenado.
Este processo é amplamente utilizado para codificar dados binários de forma que possam ser facilmente manipulados em ambientes textuais, como na transmissão de dados via e-mail, HTML e API's.

## Uso da biblioteca

```delphi
Uses
  Base64Lib;
```
#### Texto >> Base64

```delphi
var
  lEncode: IEncodeParse;
  lBase64: string;
  lBase64Size: Int64;
  lBase64MD5: string;
begin
  lEncode := TBase64Lib
    .Build
      .Encode
        .Text('Base64Lib');

  lBase64 := lEncode.AsString;
  lBase64Size := lEncode.Size;
  lBase64MD5 := lEncode.MD5;
end;
```
#### Stream >> Base64

```delphi
var
  lStream: TStringStream;
  lEncode: IEncodeParse;
  lBase64: string;
  lBase64Size: Int64;
  lBase64MD5: string;
begin
  lStream := TStringStream.Create('Base64Lib', TEncoding.UTF8);

  lEncode := TBase64Lib
    .Build
      .Encode
        .Stream(lStream, True);

  lBase64 := lEncode.AsString;
  lBase64Size := lEncode.Size;
  lBase64MD5 := lEncode.MD5;
end;
```
#### File >> Base64

```delphi
var
  lEncode: IEncodeParse;
  lBase64: string;
  lBase64Size: Int64;
  lBase64MD5: string;
begin
  lEncode := TBase64Lib
    .Build
      .Encode
        .&File('C:\Base64Lib.pdf');

  lBase64 := lEncode.AsString;
  lBase64Size := lEncode.Size;
  lBase64MD5 := lEncode.MD5;
end;
```

#### Imaga >> Base64

```delphi
var
  lBitmap: TBitmap;
  lPicture: TPicture;
  lEncode: IEncodeParse;
  lBase64: string;
  lBase64Size: Int64;
  lBase64MD5: string;
begin
  lPicture:= Timage.Picture; //VCL
  lBitmap := Timage.Bitmap; //FMX 

  // VCL
  lEncode := TBase64Lib
    .Build
      .Encode
        .Bitmap(lPicture);

  // FMX
  lEncode := TBase64Lib
    .Build
      .Encode
        .Bitmap(lBitmap);

  lBase64 := lEncode.AsString;
  lBase64Size := lEncode.Size;
  lBase64MD5 := lEncode.MD5;
end;
```

[ :arrow_up: ](https://github.com/antoniojmsjr/Base64Lib/wiki/Encode#uso-da-biblioteca)