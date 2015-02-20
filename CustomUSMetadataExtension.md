Notes for logging:

USMETADATA extension from scratch:

1. Gather fields (metadata schema)
Ref: https://project-open-data.cio.gov/schema/ 
In version-1, I will just have 'Common-Core required fields' which are:
Field	Label	Definition
title	Title	Human-readable name of the asset. Should be in plain English and include sufficient detail to facilitate search and discovery.
description	Description	Human-readable description (e.g., an abstract) with sufficient detail to enable a user to quickly understand whether the asset is of interest.
keyword	Tags	Tags (or keywords) help users discover your dataset; please include terms that would be used by technical and non-technical users.
modified	Last Update	Most recent date on which the dataset was changed, updated or modified.
publisher	Publisher	The publishing entity.
contactPoint	Contact Name	Contact person’s name for the asset.
mbox	Contact Email	Contact person’s email address.
identifier	Unique Identifier	A unique identifier for the dataset or API as maintained within an Agency catalog or database.
accessLevel	Public Access Level	The degree to which this dataset could be made publicly-available, regardless of whether it has been made available. Choices: public (Data asset is or could be made publicly available to all without restrictions), restricted public (Data asset is available under certain use restrictions), or non-public (Data asset is not available to members of the public)

2. 