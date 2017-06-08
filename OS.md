* [Overview](#overview)
* [Global](#global)
* [Local](#local)

## Overview

The OS section is where you define the OS type, size, offer and SKUs of your virtual machines. You can define the OS in two ways: globally and locally.

In general, the OS section is layed out as follows:

```json
"os": {
    "type": "Windows",
    "size": "Standard_DS1_v2",
    "publisher": "MicrosoftWindowsServer",
    "offer": "WindowsServer",
    "skus": "2016-Datacenter"
}
```

## Global

Defining the OS within the global `"os"` property is a quick way of defining the size and type of every VM within the main template. It saves you from having the same OS block multiple times, thus shrinking the size of the template.

The global OS property is inline with the main `template`, `firewall` and `provisioners` properties at the root of the JSON object:

```json
{
    "template": [ ],
    "provisioners": { },
    "os": {
        "type": "Windows",
        "size": "Standard_DS1_v2",
        "publisher": "MicrosoftWindowsServer",
        "offer": "WindowsServer",
        "skus": "2016-Datacenter"
    }
}
```

## Local

Normally it's best practice to define your VM OS types within the global block above, this way it leaves the local OS block within a VM template free to override the global one.

When you define a local OS typing within a VM template, it will override whatever you set the global one to be. So if you global one is for a size of `Standard_DS1_v2` (and other properties), but you local one is for a size of `Standard_DS4_v2`; your VM with be of size `Standard_DS4_v2`.

The local OS block is within a VM template object:

```json
{
    "template": [
        {
            "tag": "example",
            "type": "vm",
            "os": {
                "type": "Windows",
                "size": "Standard_DS4_v2",
                "publisher": "MicrosoftWindowsServer",
                "offer": "WindowsServer",
                "skus": "2012-Datacenter"
            }
        }
    ]
}
```