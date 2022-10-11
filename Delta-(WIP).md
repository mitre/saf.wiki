## To use delta:
- make sure you've updated to the newest saf-cli (current version is listed on the repo)
- $ inspec json . > profile.json 
- $ saf generate delta [stuff]

## What delta will change:
- for the control ID, title, default text, check text, and fix text - delta replaces the single quotes with double quotes
- for each tag at the bottom, the name loses its single quotes, and the values for each tag are now in double quotes
- ref gets added in (between impact and tags)

(ex: 'name' --> name ~ stuff like that^)

## What delta will NOT change:
- FORMATTING, it will get worse :)

- maybe compare the .xml with the updated version to see if anything else changed?