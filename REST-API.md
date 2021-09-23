GitHub REST API use on the Gallery:

* Find SHA (id) of latest commit on master branch at /commit/sha
https://api.github.com/repos/zoomicon/READCOM_Gallery/branches/main

* List Gallery main folders:
https://api.github.com/repos/zoomicon/READCOM_Gallery/git/trees/PUT-THE-SHA-HERE?recursive=1

    If you browse this with JSON viewer (e.g. with Firefox) can usually click the "url" value e.g. for item with "path" value "Gallery/Activities" to navigate deeper

* Download file content:

    for item with path X in the repository (under master branch), use https://raw.githubusercontent.com/zoomicon/READCOM_Gallery/master/X

    e.g. for Gallery/Assets/Images/Speech%20Bubbles/SpeechBubble-06.svg use https://raw.githubusercontent.com/zoomicon/READCOM_Gallery/master/Gallery/Assets/Images/Speech%20Bubbles/SpeechBubble-06.svg

***

Can also examine the contents with free REST Debugger from https://www.embarcadero.com/free-tools/rest-debugger (also has "Copy Components" button to copy Delphi code using TRESTClient etc. components to your clipboard) with following settings:

Request

* Method: GET
* URL: see above

Response

* Tabular Data
* Use Types: String
