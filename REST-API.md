GitHub REST API use on the Gallery:

* Find SHA (id) of latest commit on master branch at /commit/sha (get the SHA from resulting JSON)
https://api.github.com/repos/zoomicon/READCOM_Gallery/branches/main

    alternatively, to get only the SHA value, you can try using CURL as:

    > curl -s -H "Accept: application/vnd.github.VERSION.sha" "https://api.github.com/repos/zoomicon/READCOM_Gallery/commits/main"

* List Gallery main folders:
https://api.github.com/repos/zoomicon/READCOM_Gallery/git/trees/PUT-THE-SHA-HERE?recursive=1

    If you browse this with JSON viewer (e.g. with Firefox) can usually click the "url" value e.g. for item with "path" value "Gallery/Activities" to navigate deeper

***

Can also examine the contents with free REST Debugger from https://www.embarcadero.com/free-tools/rest-debugger (also has "Copy Components" button to copy Delphi code using TRESTClient etc. components to your clipboard) with following settings:

Request

* Method: GET
* URL: see above

Response

* Tabular Data
* Use Types: String
