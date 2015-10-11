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
- sharpen for final size (unsharp mask)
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

# Defaults for Village Image Workflow
## White Background
All our Articles are using a white background. We made this choice:

1. **Better Focus:** A white background delivers the most simple design. This allows for most compact delivery of the story. If we need to highlight something it will stand out more in a simple design.
2. **Smaller File Sizes:** If you were to use a transparent background, you need an alpha channel. To make a long story short, this will take about 500% more file size. Meaning 5x longer loading times of our pages.
3. **Faster Image Processing Workflow:** Creating images with high quality transparent background takes more time. We rather use this time to create more content for you.

# Photo Workflow
## Important Rules
### Start with Uncompressed Images
Make sure that the image you start with is stored uncompressed. If you begin with photos, shoot RAW and not JPG. If you make snapshots or do photo rendering, choose PNG or TIFF, do not choose JPG. Even if at the time of creating the image you can not see a quality difference, image processing steps such as Curves, Saturation or also saving in JPG will amplify the JPG artifacts.

## Overview
Process in the order below for optimum results

1. Set black and white and mid point (Levels)
2. Adjust brightness and global contrast (Curves)
3. Adjust colors (Hue & Saturation)
4. Quality scale down (Gaussian Blur + Scale)
5. Sharpen for final size (Unsharp Mask)
6. Save as jpeg, optimize compression

## Set black and white and mid point (Levels)
- Open the Image in GIMP
- Open Menu►Colors►Levels ...
- Set White Point (White Triangle in Input Levels)
   - Move the White point from outside to inside. While you do keep an eye on the image. Especially observe the highlights in the image. 
   - Stop moving as soon as you begin to loose high light detail. Now move carefully backwards until all high light detail is recovered. This is your white point
-  Set Black Point (Black Triangle in Input Levels)
   - Works exactly the same way for your black points
- If your true white and black points needed to be corrected, your image now should already have more oomph 
- Set Mid Point
   - Grab the gray triangle. When moving to the left, you will make the image overall more dark. Moving to the right will make it more bright. Adjust it so your image looks natural.
- **Tip:** GIMP only has 8 bit color depth per gun (Red, Green and Blue). This means you only can have 256 shades of one hue. If your image has fine gradients, you will be able to see an artifact called color banding. they look like stair steps. When adjusting Levels, you will reduce the available shades even further. Especially when processing rendered pictures with fine gradients, this can become a very badly visible artifact. To counter this problem, we process the Levels and Contrast before scaling. Scaling down will trade resolution versus available number of shades and fixes this problem. As such it is important to begin with a much higher resolution than you will publish.

### Suggestions for illustrations of above chapter
- **Before:** Image before Levels. Already perfectly cropped and scaled. Focus is to show the Before and After effect
- **Levels Before:** Snapshot of Levels Window before Adjustment
- **Levels After:** Snapshot of Levels Window after Adjustment
- **After:** Image after Levels. Already perfectly cropped and scaled. Focus is to show the Before and After effect

## Adjust tonal distribution and global contrast (Curves)
### Tonal Distribution Adjustment
Once in a while you get an image, that even after adjustments of Levels will just feel wrong in terms of Tonal Distribution. These problems are hard to put into words, but easy to see. So we whenever we come across such a problem, we will publish each problem in a series of three images: 

1. Image that shows problem before Curves
2. Curves that Fixes the Problem
3.  Fixed Image

### Basic Function of Curves Control Panel
1. To open Curves: Menu►Colors►Curves
2. By default the **Channel:** "Value" is selected. In this context Value means Brightness (**Tip** Same as the V and HSV means Brightness, but others call it HSB). 
3. **Idea:** Visual representation of a Look up Table of 256 values. This is because you have 8 bits per Channel. On the bottom you have the Input, to the left you have the output. The gradients to each side show you which side is for the dark values, which side is for the bright values. 
4. **Mapping of Input to Output:** If the output is exactly like the input, you will have a straight diagonal line. By changing the shape of this line, you will map different output to inputs. There are a few basic shapes, that will get you going. Once you get the idea, you will begin with the basic shapes and then go from there to tune according to what the image needs to be tuned

### Basic shapes

1. Add Contrast: S-Curve: Highlights up, Shadows down
2. Remove Contrast: S-Curve: Highlights down, Shadows up
3. Brighter Image: Mid Tones Up
4. Darker Image: Mid Tones Down

While you adjust the curve, look at the image and you will soon get a feeling of what to do. What is cool about this is that these are starting points. You can tweak it precisely to what the image need and you can combine the shape = functions to treat the image to precisely what it needs. E.g. you could increase contrast to highlights but reduce contrast in shadows.

### Do not work with Brightness and Contrast Control Panel
There is a Control Panel "Brightness and Contrast" in GIMP. It is very easy to use, but the results are ho hum. Instead when adjusting contrast with Curves you will need more time to develop the skill to do so, but the results are great. The reason is the greater control. Say you have an image that requires more contrast in the shadows, but no additional contrast in the highlights. Using curves you easily can do this, using the contrast slider, you can only choose to either blow out the highlights or the shadows.

Also this adjustment will be shown with problem images, curves to fix it and fixed image


## Adjust colors (Hue & Saturation)
### Open the Control Panel
Menu►Colors►Hue-Saturation

### General Saturation adjustment
Most of time you simply need to adjust the Saturation to suit the image. It is common that they are either too flat or too colorful. A simple move of the slider will fix that

### Fix local color problems
Sometimes you get an image, where one color is too bleak or too intensive. If you are lucky, you can isolate that color by selecting one of the 6 primary colors and the adjust saturation. If this does not work, use the selection tool to only select the problematic area and then adjust the colors. This is especially a common problem in Photo realistic rendered images. 

## Crop
### Crop tool for Images with background
1. **Crop Tool:** Use the crop tool to select what you want to keep of the Image. 
2. **Adjust Position:** After you made the selection, you can fine tune the position of the 4 sides or 4 corners until it is precisely right. 
3. **Autoshrink:** In the tool options you can use Auto Shrink to automatically shrink the selection to the size of the objects.
4. **Zoom:** You can zoom in during cropping for pixel accurate crops. 
5. **Aspect Ratio:** We sometimes require images in a fixed Aspect Ratio. We mostly use 16:9. You can fix the Aspect Ratio in the Tool Options of the Crop Tool. Sometimes you will have to add to the Canvas Size first to be able to crop in the desired aspect ratio.
6. **Return:** Hit return key when done to execute the crop

### Auto Crop
1. **When to use:** When you have a solid color background
2. **Call:** Menu►Image►Autocrop Image
3. **Solve Problem:** If Autocrop does not work, most likely you will have some stray pixel that stops it. This is a common problem if you use JPG. Switching to use PNG will stop this from happening. Use the crop tool for a rough crop and try the Autocrop again


## Quality scale down (Gaussian Blur + Scale)
See → "Quality Scaling in Gimp" in this Article

## Sharpen for final size (Unsharp Mask)
1. Make sure your image scale is set to 100%
2. Menu►Filters►Enhance►Unsharp Mask ...
3. **Radius:** Set to 1 px
4. **Threshold:** Set to 0
5. **Amount:** Begin with 0.3, move in both direction until you find that the picture has enough sharpness, but you do not yet get too much sharpening halos

## Save as jpeg, optimize compression
1. Make sure you have your image view set to 100% You will use it to judge image quality when adjusting JPG quality settings.
2. Menu►File►Export As...
3. Make sure the option "Select File Type (By Extension) is ticked
4. You usually worked on a PNG, not change the file type to .jpg in the file name
5. If you store your processed images in a separate folder, change folder now
6. Press "Export Button"
7. Options:
   - **Show Preview in Image Window:** On. Use it to judge the image quality of the output when making balance decision, especially when adjusting the quality setting
   - **Quality:** 80 is a good setting to start with. You may need to save the picture, than load it and see both file size and image quality to choose the best balance between file size and quality
   - **Optimize:** On
   - **Progressive:** On
   - **Use Quality Settings from Original Image:** off

   - **DCT Method:** Floating-Point
   - **Sub Sampling:** If no degradation, use 4:2:2, otherwise 4:4:4 
   - **Save EXIF data:** Off
   - **Use restart markers:** off
  - **Save:** Press the Export Button
8. **Check:** to be sure, check file size and quality on the save file 

# Illustration Workflow
- Change background color if needed {see details below}
- Crop to 16:9 proportion (if applicable)
- Quality Scale down to final size {see details below}
- Add call outs (if needed)
- Change image to indexed color. Optimize color depths
- save as PNG

# Motivation for Image Processing
## Smaller File Sizes
Nowadays Images easily are Megabytes. For the purpose to use them in an Article or within a Software, often the size of Kilobytes will do. Reduction in size of 1:100 are very easily possible. This means your drive will get full 100 x slower and your Article will download 100 x faster. 

## Better Image Quality
We will demonstrate lots of methods to increase the image quality, such as optimizing contrast, optimizing colors and optimizing sharpness. This will make your images look much better!

## Better Story Telling
We use pictures to tell a story. The better the picture tells the story, the less words we need to use in the accompanying Article. Skillful image processing does highlight the story elements and dim all distractions.

# Gimp Image Processing

## Remove Background
### Select and delete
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

### Color to Alpha
If the background is all one color, use the function: Menu►Transparency►Color to Alpha... Sometimes it makes sense to combine the two methods. If possible use Color to Alpha for best results.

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

