---
title: Access pixel data in TextureData
type: docs
weight: 7
url: /nodejs-java/access-pixel-data-in-texturedata/
description: Read or write pixel data in TextureData
---

{{% alert color="primary" %}}

This is supported by version 23.4 or greater.

{{% /alert %}}

## **Write pixel data**

Use the following class to define texture encoders and texture decoder:

{{< highlight "java" >}}
var aspose = aspose || {};

aspose.threed = require("aspose.3d");

// Create a 128x128 RGBA texture and fill it pixel by pixel
var tex = new aspose.threed.TextureData(128, 128, aspose.threed.PixelFormat.A8R8G8B8);
var mapping = tex.mapPixels(aspose.threed.PixelMapMode.WRITE_ONLY);
var pixels = mapping.getData();
var p = 0;
for (var y = 0; y < 128; y++) {
    for (var x = 0; x < 128; x++) {
        pixels[p + 0] = 255;//alpha
        pixels[p + 1] = 255;//red
        pixels[p + 2] = 0;//green
        pixels[p + 3] = 0;//blue
        p += 4;//next pixel
    }
}

// Save the texture to a PNG file
tex.save("red.png");
{{< /highlight >}}

## **Transform pixel format**

With `transformPixelFormat` you can easily change the texture's pixel format:

{{< highlight "java" >}}
tex.transformPixelFormat(aspose.threed.PixelFormat.R8G8B8);//now the texture data contains no alpha channel.
{{< /highlight >}}

## **Load a texture from an image file**

`TextureData.fromFile` decodes an image file into raw pixels, which can then be transformed or inspected:

{{< highlight "java" >}}
var tex = aspose.threed.TextureData.fromFile("test.png");
tex.transformPixelFormat(aspose.threed.PixelFormat.G8);//now the texture data only contains green channel in pixel.
{{< /highlight >}}
