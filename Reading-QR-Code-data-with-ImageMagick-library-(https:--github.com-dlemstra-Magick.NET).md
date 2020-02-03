(easiest example to start with)

- First you will need to install https://www.nuget.org/packages/ZXing.Net.Bindings.Magick/ ZXing.Net binding for usage with Magick.Net library.

Then all you have to do:

```csharp
var reader = new BarcodeReader();
reader.Options.PossibleFormats = new List<BarcodeFormat> {
  BarcodeFormat.QR_CODE
};
using (var image = new MagickImage(filepath)) {
  var result = reader.Decode(image);
  if (result != null) {
    return result.Text;
  }
}
return null;
```

