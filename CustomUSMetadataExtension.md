Notes for logging:

USMETADATA extension from scratch:

1. Gather fields (metadata schema)
Ref: https://project-open-data.cio.gov/schema/ 
In version-1, I will just have 'Common-Core required fields' which are:

Field	        Label
title	        Title
description	Description
keyword	        Tags
modified	Last Update
publisher	Publisher
contactPoint	Contact Name
mbox	        Contact Email
identifier	Unique Identifier
accessLevel	Public Access Level


2. Examples of son are:
Ref: https://project-open-data.cio.gov/examples/catalog-template.json 
Basic:
{
        "title": "Data Catalog",
        "description": "Version 1.0", 
        "keyword": ["catalog"], 
        "modified": "",
        "publisher": "",
        "contactPoint": "",
        "mbox": "",
        "identifier": "",
        "accessLevel": "",
        "bureauCode": [""],
        "programCode": [""],
	"accessURL": "",
	"format": "application/json"
    }

Steps:
1. Add these custom fields
2. Make them required
3. write reg-ex to validate
4. check json output. 

Last- sean's version is similar. Compare it. 
