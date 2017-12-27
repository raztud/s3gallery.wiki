TODO

1. Display names of the folders

When browsing an S3 folder, the default names of the subfolders will be the upload name (eg: `my_pics/`). If you want to display something else, for example: "Greece 2017 Holiday" you can upload a file called index.json with 
the key -> the s3 folder name 
and the value -> the display name. 
Example:
```
{
  "my_pics": "Greece 2017 Holiday"
}
```
This file can be uploaded in any folder and it will have effect only for the folders contained in this one.
