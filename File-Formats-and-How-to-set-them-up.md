# Metadata.GCMD
this file is used to set up the metadata, that shows in the details pane in the menu
it supports the following fields 
## Breakdown
### SkinName 
SkinName is a REQUIRED string that decides what title to use on the button and the title field, 
- `"SkinName":"My Cool Skin Name"`

### Description
Description is a REQUIRED string that is used in the Description Box Field
- `"Description":"this is a cool piece of text"`

### Author 
Author is a REQUIRED string that is used in the Author Field in the menu

- `"Author":"The Real John Doe"`

### Version 
Version is a string that is used for you to keep track of the particular version of your skin pack, it shows up in the version field in the menu

- `"Version":"1.0.0"`

### PackFormat
PackFormat is a string that determines what version of the ultraskins Pack standard your skin is made for 

- `"PackFormat":"4.0"` 

### IconOveride [Unused - Not Recommended]
IconOveride is a string that will be used to override the image used for the icon with a different one

- `"IconOveride":"NotAnIcon.png"`

## Example
```
{
  "SkinName": "My Cool Skin Name",
  "Description": "this is a cool piece of text",
  "Author": "The Real John Doe",
  "Version": "1.0.0",
  "PackFormat": "4.0"
}
```

# Pack.GCMD
this file is used to set up MultiPacks, Aka a folder with multiple skins inside it
it supports the following fields 

NOTE: thunderstore direct download is not supported with MultiPacks due to an issue with r2modman. This is not something I can fix

### PackName
PackName is a REQUIRED string that names your pack of skins 

- `"PackName":"My Cool Pack"`

### SubDirectories
SubDirectories is a REQUIRED String array it is the names of each folder in your mod you want ultraskins to recognize as a skin

-   "SubDirectories": ["Folder1","Folder2","Folder3"]

## Example 
```
{
  "PackName": "My Cool Pack",
  "SubDirectories": [
    "Folder1",
    "Folder2",
    "Folder3"
  ]
}
```