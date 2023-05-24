# Uploading Attachments via API

The below steps are followed to upload attachments. It is assumed that direct attachments are being created for a resource. So, attachments for a new collection object are being created. At the end, the additionally steps required to create an attachment for an existing resource are mentioned.

## Step 1 - Getting asset specifics from the backend </br>

Before a file is uploaded to the asset server, specify generated `token` 
and `attachmentlocation` that defines specs of the upload to the asset server are need.
To generate this, use the `attachment_gw/get_upload_params/` endpoint which 
takes in the filename as a query parameter and returns the `token` and 
`attachmentlocation`.

## Step 2 - Uploading file to the asset server </br>

Next, the file is uploaded to the asset server as formData. To do so, formData
instance needs to be created with the following specs:

```
file: filename
token: token from previos step
store: attachmentlocation from previos step
type: 0
coll: the collection for attachment

```
The formData when posted to the asset server will upload the file.

## Step 3 - Making an attachment resource. </br>

Define a new attachment resource using the following JSON object:
```
{
    "ordinal": index,
    "attachment": {
        "attachmentlocation": attachmentlocation,
        "mimetype": mimeType,
        "origfilename": original file name,
        "title": original file name,
        "ispublic": true,
        "tableid": table id for base 
    }
}
```

## Step 4 - Post request for collection object </br>

Make a post request for collection object with `collectionobjectattachments` as
an array of attachments JSON defined previously. For example, if a new collection object
is created with two attachments, then the final JSON representation of collection object 
will look like:
```
{
    "collection": "/api/specify/collection/4/",
    "catalognumber": "#########",
    "altcatalognumber": null,
    "cataloger": "/api/specify/agent/1514/",
    "reservedtext": null,
    "text2": null,
    "guid": null,
    "determinations": [],
    "preparations": [],
    "collectionobjectattachments": [
        {
            "ordinal": 0,
            "attachment": {
                "attachmentlocation": "c14b8d3f-48e7-4b51-b224-440f753bb738.png",
                "mimetype": "image/png",
                "origfilename": "011.png",
                "title": "011.png",
                "ispublic": true,
                "tableid": 111
            }
        },
        {
            "ordinal": 1,
            "attachment": {
                "attachmentlocation": attachmentlocation_2,
                "mimetype": "image/png",
                "origfilename": originalfilename_2,
                "title": originalfilename_2,
                "ispublic": true,
                "tableid": 111
            }
        },
        {
            "ordinal": 2,
            "attachment": {
                "attachmentlocation": attachmentlocation_3,
                "mimetype": "image/png",
                "origfilename": originalfilename_3,
                "title": originalfilename_3,
                "ispublic": true,
                "tableid": 111
            }
        }
    ],
    "dnasequences": [],
    "collectionobjectcitations": []
}
```
POSTing this JSON to `/api/specify/collectionobject/` will create a new collection object with three new attachments. </br>

Attachments to existing resources: </br>

If the attachments need to be created for an existing resource, fetch that resource first using the '/api/specify/{table}/{id}' endpoint
and then append new attachments (after step 1) to the `{table}attachments` list, and then PUT this resource