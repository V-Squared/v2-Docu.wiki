*Evaluation: Which Image Processor for Images for Documentation*

# Table of Content
- Introduction
- Use Cases
- Image Processor options on PCs
- Weakness of GIMP
- Image Editing on Tablet
- Results of shootout of Pixlr versus GIMP
- Personal Experience using GIMP
- Conclusion
- Reference



# Introduction
Nobody reads documentation without illustrations. But when adding illustrations you need to do image processing on the illustrations or they will be awful to look at and suffer from very large file sizes. So we need an image processing software. 

In this document we take a very detailed look at the three leading contenders: Photoshop, GIMP and Pixlr.

# Use Cases
## Image processing on Illustrations & Snapshots
Snapshots and Illustrations usually have few used colors, high resolution and aliasing. The Image processor needs to be able to scale this in high quality, removing the aliasing (and not make it worse). It then needs to be able to convert the image into indexed color space and save it as .png with indexed colors. It need to be able to handle indexed colors with different color depth from 1 ... 8 bit. Purpose is to increasing viewing quality at final resolution and to reduce file size.

## Image processing on Photos
We edit a large photo shoot in Lightroom and are in the process to change to Darktable. For a small number of images it is more efficient to work with an Image Processing App. As such it needs to be capable of applying the standard photo image processing steps. Purpose is to increasing viewing quality at final resolution and to reduce file size.

# Image Processor options on PCs
|                           Features |    PhotoShop    |        Gimp       |   Pixlr Editor  |
|-----------------------------------:|:---------------:|:-----------------:|:---------------:|
|                               Cost |  10 USD / month |        free       |       free      |
|                          8 bit PNG |       Yes       |        Yes        |        no       |
|                             16 bit |       Yes       |    in GIMP 2.10   |        no       |
|                               Size |       1 GB      |       100 MB      |      10 MB      |
|              Launching Application |       Slow      |         OK        |       Fast      |
|                                 UI | Photoshop Style |  Photoshop Style  | Photoshop Style |
|                         work speed |       fast      |        fast       |       fast      |
|                             Layers |       Yes       |        Yes        |       Yes       |
|                      Layer Effects |       Yes       |         No        |        No       |
|            Call Outs / Annotations |       Yes       | Yes (via Brushes) |       Yes       |
|   Supports locally installed fonts |       Yes       | Yes (but not all) |       Yes       |
|                      Documentation |    Excellent    |     Very Good     |     Nothing     |
|                  YouTube Tutorials |       Good      |     Excellent     |     Nothing     |
| Loading and saving on synced Drive |       Yes       |        Yes        |       Yes       |


## Photoshop
It is the gold standard in Image Editing. However, for what we need, it is overkill. It is only available as a monthly subscription. It has many powerful features, such as lens corrections, perspective corrections, panorama stitching, 3D drawing etc that the others do not have. But then again, we do not need these features

## GIMP
It has everything we need. It is free of charge, it works similar to Photoshop. We will use this for mostly for 8 bit PNG, as for photos we can work with Pixlr Editor and it is more light and the GUI slightly more smooth. I use GIMP since years. It works reliable. As for more advanced functions, you can use Photoshop plugins, as it can use the exact same plugins. 16 Bit will be added some time.

- [GIMP home page](http://www.gimp.org/)

## Pixlr Editor
It launches faster, use less space on your Disk and it has all image processing for photos. And you can It does not support 8 bit PNG. So we will use this for regular image processing on Photos, as it is more light than GIMP and GUI is more smooth than GIMP. Pixlr is from Autodesk. It is has excellent reviews.

- [Pixlr Editor on Google Chrome Web Store](https://chrome.google.com/webstore/detail/pixlr-editor/icmaknaampgiegkcjlimdiidlhopknpk)
- [Pixlr Web Site](http://pixlr.com/)
- It has library functions for Flickr, Facebook, Picasa Pixlr. We need to explore how they work

## Weaknesses of Pixlr Editor
- No Save As function
- No PNG 8 bit support
- Its layered file format is proprietary

## Understanding the Pixlr Choices on the AutoDesk Site:
Express is great for Tablet (can be used with finger + touch screen)
Editor is Photoshop like Image Editor for Desktop -> Requires big screen and mouse
Touch Up is a standalone program (does not run in a Browser. It is very simple, maybe too simple)
O-Matic: Instagram style stuff


# Weakness of GIMP
## No Layer effects
This means all editing is destructive. There are some workarounds such as blending masks. I have to learn about them. So we go back to the old style of creating a copy of the Image we liked as a Layer and then continue on in editing. If editing goes awry, we will roll back to the latest image layer we liked.

After working a while without layer effects it seems this will be acceptable. I will write a tutorial once my workflow has become more mature.

## No 16 bit (yet)
16 bit is coming in GIMP 2.10. That being said, I have worked now probably on a thousand images for the V² projects and I have not had one case where I needed 16 bit. 16 bit would be helpful at extreme color changes or extreme curves changes and when working in high resolution raw images. None of that we do for documentation purposes

# Image Editing on Tablet
## Ideas on workflow how image editing on Tablet makes sense → Speed
Current tablets can have very good built-in cameras. The Onda tablet we have is such example. When shooting photos with the tablet, it could be faster to immediately see the result and judge the quality, as the screen is of high enough resolution. Reshoot if no good, keep it if good. Immediately edit for use, such as Level, Curves, crop and scale and sharpen and choose jpg quality (60%) Then upload to drive.

To work on the tablet before uploading makes uploading fast. Uploading could be straight to Google Drive to the relevant folder.

## Candidates for Image editing on tablets
### Pixlr Express
- [Pixlr Web Site](http://pixlr.com/) from AutoDesk
- GUI designed for tablets
- requires intel CPU (our Onda Tablet has Intel CPU)
- Has all editing functions we need

# Results of shootout of Pixlr versus GIMP
After using Pixlr in parallel with GIMP for a while, I come to the conclusion we will only use GIMP. This is for a number of reasons:

- Pixlr runs on Adobe flash. I am removing every software using Adobe flash, as flash makes too much trouble
- Pixlr can only do unsharp mask 2px or bigger. This is bad. We mostly need unsharp mask 1px. Using 2px creates ugly halos and is not acceptable
- Pixlr can not work with indexed color. 80% of our images are illustrations with 3 or 4 bit PNG. Not being able to use indexed colors will dramatically increase our memory usage and slowing page loading times
- GIMP can work fast on google drive, by means of using a synced folder. Will be documented more in a dedicated tutorial. If anyone is curious, ask HC.
- Writing Tutorials on how to do our image processing workflows for two software packages is twice the workload for me (HC). I am extremely busy writing already
- When working with layers both programs produce different file formats that are not compatible. So if we were to accept both programs, one would need to learn both. So learning curve is double for everyone.
- Pixlr has virtually no documentation. Instead GIMP has a very rich documentation on many levels. It is almost as good. If you want to learn through YouTube Tutorials it might be even better supported than Photoshop.
- It is confusing to use two image processors that are slightly different and have slightly different shortcuts. This I only pick one!

# Personal Experience using GIMP

## GIMP is a good tool after getting used to it
I am using GIMP now exclusively for Image Processing for the last few months. It has been quite a change after more than 20 years of using Photoshop. Initially I felt GIMP was clumsy where Photoshop was elegant. But as it turns out this was an unjustified prejudice. GIMP has a different philosophy in the UI. And it also has different idiosyncrasies than Photoshop. After I got used it I feel working with GIMP is smooth and elegant. 

## Great documentation
What took me by surprise is the great documentation. The GIMP built-in help and GIMP online documentation is technical but detailed. You also can find lots of Articles on the internet and lots of training videos on youtube. Their quality is amazingly great. I never struggled to find good documentation to solve any specific problem I ran into.

## Missing adjustment layer is not such a big deal
I first was very put off by the missing adjustment layer and expecting it to be a big impediment. The reality was different. In Photoshop I always needed to make a layer duplicate for the unsharp mask, as this effect was not available as adjustment layer. So now I simply make a duplicate before applying curves, colors and unsharp mask. No big difference in real life.

## Steep learning curve with happy end
GIMP is a large software. A steep learning curve is expected. This is no difference when comparing to Photoshop, Solidworks, Blender, KiCAD or any other big software package. Once you get through the learning curve, using GIMP is very rewarding and fun.

## Greatly reduced learning curve with custom tutorials
We will write custom tutorials for frequently required image processing needs. They will be easy to follow for anyone.

## Smaller workfiles
When working in Photoshop I always was frustrated on how big your work files become when saving all layers. GIMP on the other hand produces much smaller files. A two layer file with a backup of the original image manages to be slightly smaller than the original. A photoshop file would be easily three times that file size!

## GIMP is the standard in the Open Source Community
Since we are going fully Open Source, it makes sense to choose Software required for our projects which is most popular in the Open Source Community.

# Conclusion
## Benefits within Core Team
After getting used to GIMP I feel not different nor less productive using GIMP versus Photoshop. Quite the opposite. Thanks to GIMP being free we can install it on any engineer’s computer:

This means every engineer now can do the basic image processing by himself when making snapshots of technical drawings or taking photos with their mobile phone. They save time, as they do not need to synchronize with the Art-Person who is the only one with a license for Photoshop.  The Artist saves time too, as he / she no longer need to do the image processing for the engineers anymore.

GIMP is a big milestone in our efforts to make the engineering department's workflow more smooth. 

## Benefits for our new GitHub Workflow
As of end of 2015 we are beginning to move our documents and images from internal server to our V² Open Source GitHub repository. All out Image Processing is done with GIMP, which is the standard in the Open Source community, making it most easy for others to use or improve our shared images. And with every published GIMP workflow we are contributing documentation to the GIMP Community. 

# Reference
- [Trello Card►Image Editing](https://trello.com/c/V80dePd9)

