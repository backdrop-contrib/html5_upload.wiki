Welcome to the html5_upload wiki!

## PHP limits (FYI)

@AlexHoebart-ICPDR [shares](https://github.com/backdrop-contrib/html5_upload/issues/15):

> I used this modules for nodes with images fields and only realized after a while that I could not upload more than 20 files in one go.
> When I selected more than 20 files in the file upload dialogue, there was no error message but only the first 20 files were actually uploaded, the rest was silently ignored.
> I found out that this was due to the php.ini setting [max_file_uploads](https://www.php.net/manual/en/ini.core.php#ini.max-file-uploads) set by default to 20. It can be changed on per directory basis, but not in a PHP script.
> I just put this here for anybody's info. Maybe a warning in the module would be useful, if the number of files selected for upload exceeds the PHP limit.

## Styling

There was a question on how to style a form field. One possibility is by adding:

```
.form-managed-file .form-file {
  padding: 1.5rem;
  margin: .5rem;
  border-radius: 5px;
  border: 2px dashed #e9e0c3;
  background-color: #f7f4e9;
  box-shadow: 0 0 4px rgba(0,0,0,.2);
}
```

You can also add any text you feel appropriate as guidance in the description of the field.

![CleanShot 2024-07-12 at 17 15 17@2x](https://github.com/user-attachments/assets/afe69411-d24d-424b-a090-35e8ed5d5e8c)
