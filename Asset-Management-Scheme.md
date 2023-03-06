Asset management in this game will be done in a directory structure whose individual files' content and full path are dictated by conventions.

# Why use Conventions?

In order to help manage the massive number of assets that will be generated through the text-to-game process, some definitions and conventions need to be adopted.  Conventions allow us to, based on, for example, the name of an asset, understand automatically where it is stored and some information about how to process/use it.  Without convention, each of these things would have to be explicitly checked or coded resulting in unnecessary time and complexity. 

## Content type conventions

This category of convention allows us to make assumptions about the "type" or content of an asset.  For example, if the convention adopted is that all still photos are in the jpeg format with a ".jpg" extension, we can then we know to produce images in jpeg format and when we need to refer to an image asset, we can assume that it's file ends in .jpg.

## Content location conventions

This category of convention allows us to make assumptions about where an asset is stored.  If the convention says that all assets are stored relative to a "story" directory and that assets for a particular story are in a subdirectory of the "story" directory, etc, it becomes trivial to find a particular asset because there will exist a convention that allows for the immediate addressing of that asset. 

# LTDT Asset Conventions

## Assets

An Asset in LTDT is an abstract way of referring to files and directories.  They form a hierarchy of concepts that range from the most general "story" assets which encompass all things related to a particular story all the way down to individual files containing single prompts to be sent off to generative APIs. The goal is to be able to easily and intuitively find and use assets without passing around large amounts of data.  For example, if you wanted to use the portrait of two characters in a story, you would only need to know the [[Asset ID]] of both characters and be able to formulate the [[Asset ID]] of each character's portrait.

## Asset ID

All [[Assets]] in LTDT have IDs.  An Asset ID is a "/" separated list of snake cased identifiers that is unique per asset.  Given an Asset ID, it is trivial to find the file or files associated with that asset.  Asset IDs themselves cannot have file extensions and so any file extension on a file associated with that Asset can be assumed by convention.  For example, if an Asset ID is passed to a process expecting a jpeg, that process will take the Asset ID and suffix the resulting file system path with a .jpg file extension.


## Asset Types
Here are some Data Types that are necessary to build coherent conventions around.  Many of these types are classification of text strings for a particular purpose and/or the files that hold them.  For example, a CSV might be a just be a text file but it's useful to disambiguate it's purpose from any other file ending with .txt, so it has a distinct extension.  When dealing with generative systems which broker in various forms of text, understanding that what looks like an arbitrary string is actually a well formed "prompt" or some random piece of context can be important.

### Prompt and PromptFile
A Prompt is a string specifically designed to be sent as-is to a LLM API such as ChatGPT. A PromptFile is a file containing exactly one prompt and has the extension `.prompt`.

### Context and ContextFile
A Context is a string that represents a fragment of a prompt.  A prompt may be formed by concatenating many contexts together.  For example, a prompt asking for the dialog between two characters may have a dialog preamble and contain the personality contexts of both characters as well as the story arch context for the dialog being written.  A ContextFile is a file containing exactly one context and has the extension `.context`.