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

## Other notable things:
- this was the original delta branch: https://github.com/mitre/saf/pull/485 (has been pushed into this repo)
- delta takes lines that are not labeled with 'desc' and sticks them in at the bottom (between tags and Inspec code)
- formatting should be adjusted, maybe having 2 runs - 1 for formatting the files in a way that delta likes, and then the 2nd run being delta?
- if the controls are formatted to be 80 lines, or not formatted, delta spits out the same behavior with the extra text
- parameterizing stuff