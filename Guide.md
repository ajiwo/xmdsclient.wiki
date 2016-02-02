# xmdsclient (WIP) API Guide

```c
#include <xmdsclient/xmds.h>
```

### Configuration
Most function pass a configuration variable of `xmdsConfig` type.
```c
typedef struct _xmdsConfig {
    const char *serverKey;        /*!< server key */
    const char *hardwareKey;      /*!< hardware key */
    const char *url;              /*!< CMS url */
    const char *saveDir;          /*!< directory to store downloaded file */
    long maxChunk;                /*!< chunk size when downloading large file */
} xmdsConfig;

```

### Register Display
Register Display is used to add a new display to the CMS or receive updated settings for an existing display.

```xml
<!-- WSDL -->
<message name="RegisterDisplayRequest">
    <part name="serverKey" type="xsd:string" />
    <part name="hardwareKey" type="xsd:string" />
    <part name="displayName" type="xsd:string" />
    <part name="clientType" type="xsd:string" />
    <part name="clientVersion" type="xsd:string" />
    <part name="clientCode" type="xsd:int" />
    <part name="operatingSystem" type="xsd:string" />
    <part name="macAddress" type="xsd:string" />
</message>
<message name="RegisterDisplayResponse">
    <part name="ActivationMessage" type="xsd:string" />
</message>

```

```c
xmdsNode *xmdsRegisterDisplay(xmdsConfig cfg, const char *clientName,
                              const char *operatingSystem, const char *clientType,
                              const char *clientVersion, int clientCode,
                              const char *macAddress);


registerDisplayEntry *xmdsRegisterDisplayEntry(xmdsNode *node, int *dlen);
registerDisplayDetail *xmdsRegisterDisplayDetail(registerDisplayEntry *entry, int index);

```
`xmdsRegisterDisplay` sends request and parses the response from CMS and returns it as a `xmdsNode`.

The CMS returns `ActivationMessage` which is an XML containing display entry which might look like the following:
```xml
<?xml version="1.0"?>
<display status="0" code="READY" message="Display is active and ready to start." version_instructions="">
  <settingsPassword type="string">secret</settingsPassword>
  <collectInterval type="int">35</collectInterval>
  <orientation type="int">0</orientation>
  ...
</display>

```
We will refer that `display` as displayEntry, and those `settingsPassword`, `collectInterval`, `orentation`, etc, as displayDetail.

`xmdsRegisterDisplayEntry` extracts displayEntry from xmdsNode and gives the number of displayDetail within the displayEntry.
`xmdsRegisterDisplayDetail` extracts displayDetail from displayEntry.

A typical usage of those three functions is:

```c
int num_detail;

xmdsNode *node = xmdsRegisterDisplay(cfg, "MyDisplay", "Linux", "Android", "1.0.0", 1, "aa:bb:cc:dd:ee:00");

registerDisplayEntry *entry = xmdsRegisterDisplayEntry(node, &num_detail);
printf("code: %s\n", entry->code);

registerDisplayDetail *detail = xmdsRegisterDisplayDetail(entry, 0);
printf("%s: %s\n", detail->name, detail->value); // settingPassword: secret

```

### Required Files
Required Files method returns list of files needed for the Player to play its scheduled Layouts entirely offline for the quantity of time specified by the REQUIRED_FILES_LOOKAHEAD setting in the CMS. This setting defaults to 4 days.

```xml
<!-- WSDL -->
<message name="RequiredFilesRequest">
    <part name="serverKey" type="xsd:string" />
    <part name="hardwareKey" type="xsd:string" />
</message>
<message name="RequiredFilesResponse">
    <part name="RequiredFilesXml" type="xsd:string" />
</message>
```

```c
xmdsNode *xmdsRequiredFiles(xmdsConfig cfg, int *len);

requiredFilesEntry *xmdsRequiredFilesEntry(xmdsNode *node, int index);
```

`xmdsRequiredFiles` sends request and parses the response from CMS and returns it as a `xmdsNode`.

The CMS returns `RequiredFilesXml` which is an XML containing file entries which might look like the following:
```xml
<?xml version="1.0"?>
<files>
   <file type="media" id="10" size="2466" md5="3659986d00e56c929218084aeb991cca" download="xmds" path="xibo-layout-scaler.js" />
   <file type="media" id="21" size="10721" md5="1b2c9fcdd7acee13e0a8ebbcd61f7065" download="xmds" path="21.mp4" />
   <file type="layout" id="6" size="479" md5="d809461f02725530a02fa0b60517d975" download="xmds" path="6" />
   <file type="resource" id="29" layoutid="1" regionid="3" mediaid="5" updated="102984759" />
   <file type="blacklist" />
</files>
```

`xmdsRequiredFilesEntry` extracts `file` entries from `xmdsNode` retrieved by `xmdsRequiredFiles`.

A typical usage of those 2 functions:
```c
int i, file_count;

xmdsNode *node = xmdsRequiredFiles(cfg, &file_count);

for(i = 0; i < file_count; i++) {
    requiredFilesEntry *entry = xmdsRequiredFilesEntry(node, i);
    if(!strcmp(entry->type, "media")) {
        // download the file
    }
}

```
### Get File
The GetFile method is used to request a chunk (part) of a specific file id. This file must have been present in the `RequiredFiles` return otherwise it will not be served.

```xml
<!-- WSDL -->
<message name="GetFileRequest">
    <part name="serverKey" type="xsd:string" />
    <part name="hardwareKey" type="xsd:string" />
    <part name="fileId" type="xsd:int" />
    <part name="fileType" type="xsd:string" />
    <part name="chunkOffset" type="xsd:double" />
    <part name="chuckSize" type="xsd:double" />
</message>
<message name="GetFileResponse">
    <part name="file" type="xsd:base64Binary" />
</message>
```
```c
size_t xmdsGetFile(xmdsConfig cfg, int id, const char *type, long offset, long size);

size_t xmdsGetFileNamed(xmdsConfig cfg, int id, const char *type, long offset, long size, const char *filename);
```
The implementation of xmdsclient GetFile requires you to download full-size file, ie. zero `offset`.
Passing non 0 value to `offset` will cause undefined behaviour.


`xmdsGetFile` and `xmdsGetFileNamed` are used to request full-size file, then save the file to `cfg.saveDir` directory.
The functions return the size (in bytes) of downloaded file.
The file will be downloaded as chunks but still saved as one file, if `size` is larger than `cfg.maxChunk`.

`xmdsGetFile` saves file name as "`id`.`type`", see `RequiredFilesXml` returned by CMS.  
`xmdsGetFileNamed` allow you to save the file with different name by passing `filename` a value.


example:
```c
int i, file_count;
size_t downloaded;

xmdsNode *node = xmdsRequiredFiles(cfg, &file_count);

for(i = 0; i < file_count; i++) {
    requiredFilesEntry *entry = xmdsRequiredFilesEntry(node, i);
    if(!strcmp(entry->type, "media")) {
        printf("Downloading %s size: %u\n", entry->path, entry->size);
        downloaded = xmdsGetFileNamed(cfg, entry->id, entry->type, 0, entry->size, entry->path);
        printf("Downloaded  %s size: %u\n", entry->path, downloaded);
    }
}

```



### Schedule

### Blacklist

### Submit Log

### Submit Stats

### Media Inventory

### Get Resource

### Notify Status

### Submit Screenshot
