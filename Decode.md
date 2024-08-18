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
#### Base64 >> File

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
        .&File('C:\Base64.txt');
  
  if not Assigned(lDecode) then
    Exit;
  
  lText := lDecode.AsString;
  lSize := lDecode.Size;
  lMD5 := lDecode.MD5;
end;
```
#### Base64 >> Bitmap

```pascal
var
  lDecode: IDecodeParse;
  lBitmapStream: TStream;
  lBitmap: TBitmap;
  lItem: TCustomBitmapItem; // FMX - Unit FMX.MultiResBitmap
  lRect: TRect; // FMX
  lSize: Int64;
  lMD5: string;
begin
  lDecode := TBase64Lib
    .Build
      .Decode
        .Text('QmFzZTY0TGli');

  if not Assigned(lDecode) then
    Exit;
  
  // VCL
  lBitmap := nil;
  try
    lBitmap := lDecode.AsBitmap;
    
    TImage.Picture.Assign(nil);
    TImage.Picture.Assign(lBitmap);
  finally
    lBitmap.Free;
  end;

  // FMX
  lBitmap := nil;
  try
    lBitmap := lDecode.AsBitmap;

    lRect := TRect.Create(TPoint.Zero);
    lRect.Left := 0;
    lRect.Top := 0;
    lRect.Width := lBitmap.Bounds.Width;
    lRect.Height := lBitmap.Bounds.Height;

    imgFileBase64ToBitmap.MultiResBitmap.Clear;
    lItem := imgFileBase64ToBitmap.MultiResBitmap.ItemByScale(1, False, True);
    lItem.Bitmap.Width := lBitmap.Bounds.Width;
    lItem.Bitmap.Height  := lBitmap.Bounds.Height;
    lItem.Bitmap.CopyFromBitmap(lBitmap, lRect, 0, 0);
  finally
    lBitmap.Free;
  end;

  OU

  // FMX
  lBitmapStream := nil;
  try
    lBitmapStream := lDecode.AsStream;

    imgFileBase64ToBitmap.MultiResBitmap.Clear;
    lItem := imgFileBase64ToBitmap.MultiResBitmap.ItemByScale(1, False, True);
    lItem.Bitmap.LoadFromStream(lBitmapStream);
  finally
    lBitmapStream.Free;
  end;

  lSize := lDecode.Size;
  lMD5 := lDecode.MD5;
end;
```
[:arrow_up:](https://github.com/antoniojmsjr/Base64Lib/wiki/Decode#uso-da-biblioteca)