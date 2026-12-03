---
title: Access pixel data in TextureData
type: docs
weight: 7
url: /python-net/access-pixel-data-in-texturedata/
description: Read or write pixel data in TextureData
---

{{% alert color="primary" %}}

This is supported by version 23.4 or greater.

{{% /alert %}}

## **Write pixel data**

{{< highlight "python" >}}
from aspose.threed.render import TextureData, PixelFormat, PixelMapMode

# Create a 128x128 RGBA texture and fill it pixel by pixel
tex = TextureData(128, 128, PixelFormat.A8R8G8B8)
mapping = tex.map_pixels(PixelMapMode.WRITE_ONLY)
pixels = mapping.data
p = 0
for y in range(128):
    for x in range(128):
        pixels[p + 0] = 255 #alpha
        pixels[p + 1] = 255 #red
        pixels[p + 2] = 0   #green
        pixels[p + 3] = 0   #blue
        p += 4              #next pixel
{{< /highlight >}}

## **Transform pixel format**

With `transform_pixel_format` you can easily change the texture's pixel format:

{{< highlight "python" >}}
tex.transform_pixel_format(PixelFormat.R8G8B8) #now the texture data contains no alpha channel.
{{< /highlight >}}

{{% alert color="primary" %}}

Converting a `TextureData` to or from an image file (`TextureData.save` / `TextureData.from_file`) needs a texture codec. The codecs are provided by an external image library, which the Python wheel cannot currently load — encode/decode of image files is therefore unavailable from Python at the moment.

{{% /alert %}}
