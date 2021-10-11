Hub Routes

getJbrowsePage: returns jbrowse template

getHubInfo: Returns information about a hub. Either in html form or json form depending on the accept headers

getJbrowseJsons: responsible for serving the hub info in a way that jbrowse can understand

deleteHub: Provides a way to delete a hub from the server. All generated models/labels will remain, but the data wont be able to be used by users. requires owner of hub

uploadHubUrl: how hubs are uploaded to peaklearner. Will parse through several files as defined by UCSC and their [Track Hubs](https://genome.ucsc.edu/goldenPath/help/hgTrackHubHelp.html)

setPublic: How to set a hub as public/private, requires permissions

addTrack: Add a data track to a hub, requires permissions

removeTrack: Remove data track from hub, requires permissions

getUnlabeledRegion: Retrieves a region which is unlabeled, used by jbrowse to navigate to one

getLabeledRegion: Retrieves a region which is labeled.


