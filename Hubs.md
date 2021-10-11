Hub Routes

getJbrowsePage: returns jbrowse template

getHubInfo: Returns information about a hub. Either in html form or json form depending on the accept headers

getJbrowseJsons: responsible for serving the hub info in a way that jbrowse can understand

deleteHub: Provides a way to delete a hub from the server. All generated models/labels will remain, but the data wont be able to be used by users.

