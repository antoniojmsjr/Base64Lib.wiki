`TUtilsImage.DetectImage`: Função utilizada para identificar o tipo de uma imagem.   
`TUtilsImage.DetectMIMETypes`: Função utilizada para identificar o MIMETypes de uma imagem.

`TUtilsString.GetMD5From`: Função utilizada para recuperar o MD5.   
`TUtilsString.GetSizeFrom`: Função utilizada para recuperar o tamanho. 

```delphi
Uses
  Base64Lib.Utils;
```

#### Detecção do tipo de uma imagem
```delphi
  TUtilsImage.DetectImage(Image1.Picture).AsText; // VCL

  TUtilsImage.DetectImage(Image1.Bitmap).AsText; // FMX
```
#### Detecção do MIMETypes de uma imagem
```delphi
  TUtilsImage.DetectMIMETypes(Image1.Picture).AsText; // VCL

  TUtilsImage.DetectMIMETypes(Image1.Bitmap).AsText; // FMX
```
#### MD5 
```delphi
  TUtilsString.GetMD5FromText('Text').AsText;
```
#### Tamanho
```delphi
  TUtilsString.GetSizeFromText('Text').AsText;
```
</br>
</br>
</br>
https://github.com/user-attachments/assets/9f11c087-c69e-4493-b49f-263115cc023f