Labels Routes:

getLabels: Retrieves labels for a given track

getHubLabels: Retrieves labels for a given hub

All Routes which modify the state of the labels will then update the model summaries with a call to Models.updateAllModelLabels

putLabel: Add label to a track

postLabel: Modifies an existing label in a track

deleteLabel: Delete a label from a track

Hub routes can also be passed a "tracks" list which will only modify those tracks instead of every track in the list

putHubLabel: Add Label to multiple tracks

postHubLabel: Modifies a label in multiple tracks

deleteHubLabel: Deletes a label from multiple tracks