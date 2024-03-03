## Getting WAD content locations:

The `get_<example>_region` methods return the regions for a given file in a WAD, returning decimal values as `(offset, size)`

Getting the `certificate` region would be done as follows:

```py
>>> import libWiiPy
>>> from libWiiPy import wad
>>>
>>> wad_file = open("path/to/file.wad", "rb").read()
>>> wad_data = wad.WAD(wad_file)
>>>
>>> wad_data.get_cert_region()
(64, 2560)
```

In this example, `wad_data` is the input WAD byte stream. 

| Method:                | Purpose:                              |
|------------------------|---------------------------------------|
| `get_cert_region()`    | Get the `certificate` region          |
| `get_crl_region()`     | Get the `crl` region                  |
| `get_ticket_region()`  | Get the content `ticket` region       |
| `get_tmd_region()`     | Get the `TMD` (title metadata) region |
| `get_content_region()` | Get the `content` (app data) region   |