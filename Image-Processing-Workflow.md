*Step by Step Instructions to prepare Images for documentation*

# Table of Contents
- Types of Images
- Image Processor
- Size Standards
- Photo Workflow
- Illustration Workflow
- Gimp Image Processing
- Panorama Stitching


# Types of Images
## Photos
Photos are either taken with a Camera or they are rendered as Photo Realistic Images in a 3D Application. 

Image Processing challenges:

- set black and white point (levels)
- adjust brightness (curves)
- adjust contrast (curves)
- adjust colors (Hue & Saturation)
- quality reduce size (Gaussian Blur + Scale)
- sharpen for final size
- save as jpeg, optimize compression

## Illustrations
Illustrations are either Snap Shots or Diagrams. They usually have few colors and high contrast. Our Illustrations are usually on a white background. This enables use to save in indexed colors with very few bit depths. Compared to jpg this results in better quality and the same time smaller file sizes. Our Illustrations typically do not support transparent background, as this would require PNG in 32 bit, versus most our Illustrations are PNG in 4 bit. We will begin to upload the original images too, so who need a transparent background can still process the original accordingly.

Image Processing challenges:

- quality reduce size (Gaussian Blur + Scale)
- Add Call Outs
- Remove Aliasing
- quality reduce size (Gaussian Blur + Scale)

# Image Processor
We use GIMP. As for why → [V²►v2-Docu►Image Processor Choices](https://github.com/V-Squared/v2-Docu/wiki/Image-Processor-Choices)

# Size Standards
| Name |       Use       |    Size    |
|-----:|:---------------:|:----------:|
|  90p | Small Thumbnail |  160 x 90  |
| 180p |    Thumbnail    |  320 x 180 |
| 360p |  Standard Size  |  640 x 360 |
| 720p |     Big Size    | 1280 x 720 |


# Photo Workflow
Process in the order below for optimum results

- set black and white point (levels)
- adjust brightness (curves)
- adjust contrast (curves)
- adjust colors (Hue & Saturation)
- quality scale down (Gaussian Blur + Scale)
- sharpen for final size (Unsharp Mask)
- save as jpeg, optimize compression

# Illustration Workflow
- Change background color if needed {see details below}
- Crop to 16:9 proportion (if applicable)
- Quality Scale down to final size {see details below}
- Add call outs (if needed)
- Change image to indexed color. Optimize color depths
- save as PNG



# Gimp Image Processing

## Remove Background
- If you need to correct perspective, do this first, otherwise your saved path will not line up
- Menu►Layer►Transparency►Add Alpha Channel
- Select the “Fuzzy Select Tool” aka Magic Wand in Photoshop Speak
- Tool Options: Antialiasing, Feather edges, Radius 1 px Select Transparent areas
- Threshold: You need to experiment. 8 … 15 are usually good values
- To add to the selections (such as when having cutouts) shift click
Zoom in and scroll around to check quality of selection
- Sometimes it is necessary to shrink the selection by 1 or 2 pixels
- Open Paths Palette. Right click. In popup menu select: “Selection to Path”. This will allow you to generate a selection later on when you need it by doing it in reverse using: “Path to selection”. Also some image formats allow saving the path and thus can offer transparency options in layout tools.
- press delete key to delete the background
- Menu►Select►None to deselect the selection
- Scroll around the edges at 100% to see if anything is wrong. If so, repeat the steps, but with corrective measures

### Reference
- [Gimp Forums►Color Removal and changes ...](http://gimpforums.com/thread-background-removal-and-color-changes-on-text-and-logos) excellent tutorial!

## Quality Scaling in Gimp
### Blur prior to scaling down
For high quality scaling down results you have to apply a Gaussian Blur prior to scaling down. The blur diameter in pixel need to match the scaling down factor. Say you want to scale down from 720p to 180p. You scale factor is 4:1. So you blur diameter is 4 px. Would you scale down 720p to 90p your blur diameter is 720 / 90 = 8:1 → 8px. However, in Gimp you need to enter the blur radius, which is the diameter / 2. 

### But why you do not need to do this in Photoshop
Because they do this step automatically. As such Photoshop is more user friendly for scaling down.

### How does it look like when I skip blur
Especially when you scale down illustrations with high contrast lines, you may often find jagged edges instead of more smooth edges.

### Which scaling algorithm to pic
Sinc is slightly better than cubic. The others are terrible. On nowadays computer sinc is faster and since it produces the best results this is what you should use.

### Background information on scaling
If you want to know why this is so:

- [Cambridge in Color►Image resize for web](http://www.cambridgeincolour.com/tutorials/image-resize-for-web.htm)
- [Scaling artifacts and resolution](http://www.glennchan.info/broadcast-monitors/scaling-artifacts/scaling-artifacts.htm)
- [Wikipedia►Apacial anti-aliasing](https://en.wikipedia.org/wiki/Spatial_anti-aliasing)
- [Wikipedia►Aliasing](https://en.wikipedia.org/wiki/Aliasing)


# Panorama Stitching
## When you need it for documentation
When taking a photo and you do not have a wide enough lens, then you need to stitch. Examples would be a production line in a small room.

## Dedicated Software
This is something Photoshop is reasonably good and and GIMP not really. However, there are Panorama Applications available that are standalone and which are much better than Photoshop:

- http://www.luminous-landscape.com/essays/stitching___an_advanced_aproach.shtml
- http://www.kolor.com/panorama-software-autopano-pro.html 

They are not free, but much lower cost than Photoshop and at the same time for stitching they are more powerful in function and more time saving to use and yet produce better results. You will get a good idea when watching the video of Autopano Pro.

## In Camera alternatives:
Some cameras such as most Sony models or the new Panasonic GX8 have Panorama stitching in camera.

## Walk don't pan
There is another way that produces good results with little effort. Don't shoot the standard way, which is panning your camera from the same vantage point when taking the photo series for the panorama. But walk in parallel to the subject when taking the pictures for the series. This way there is no perspective distortion to deal with. Choose a normal lens, such as 35 mm for APS-C. Then stitching can be done in GIMP very easily with little effort (due to lack of distortion).
