The easiest way to install this software is to download the executable from the relases page manually or via `wget`.

With both methods, you have to mark the file as executable or otherwise you can not execute it.

## Download via wget

You can download the executables via `wget` with the following url pattern: `https://github.com/Hundemeier/key2sACN/releases/download/<version>/<executable>`

eg: (raspberry with arm architecture)

`wget https://github.com/Hundemeier/key2sACN/releases/download/v1.0.0/key2sACN_arm`

## Mark file as executable

To mark a file as executable execute the following:

`sudo chmod 755 <executable>`

with the example from above:

`sudo chmod 755 key2sACN_arm`
