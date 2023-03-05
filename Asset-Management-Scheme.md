Asset management in this game will be done in a directory structure whose individual files' content and full path are dictated by conventions.

# Why use Conventions?

In order to help manage the massive number of assets that will be generated through the text-to-game process, some definitions and conventions need to be adopted.  Conventions allow us to, based on, for example, the name of an asset, understand automatically where it is stored and some information about how to process/use it.  Without convention, each of these things would have to be explicitly checked or coded resulting in unnecessary time and complexity. 

## Content type conventions

This category of convention allows us to make assumptions about the "type" or content of an asset.  For example, if the convention adopted is that all still photos are in the jpeg format with a ".jpg" extension, we can then we know to produce images in jpeg format and when we need to refer to an image asset, we can assume that it's file ends in .jpg.

## Content location conventions

This category of convention allows us to make assumptions about where an asset is stored.  If the convention says that all assets are stored relative to a "story" directory and that assets for a particular story are in a subdirectory of the "story" directory, etc, it becomes trivial to find a particular asset because there will exist a convention that allows for the immediate addressing of that asset. 

