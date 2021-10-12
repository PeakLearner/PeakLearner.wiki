The models is another integral part to PeakLearner, like the jobs system. When a label is added/modified, the model summary will be updated as well, comparing the current labels to the model and checking for errors. 

Models Routes:

getModel: Retrieves the best fit model given a query. If the query overlaps multiple contigs then it will load multiple models.

putModel: How models are saved from the compute engine

getHubModels: Retrieve all the models for a given hub/region

getTrackModelSums: Used by jbrowse to view the modelSums for a given track

getTrackModelSum: Retrieves the modelSum for a given contig

getAllModelSums: Gets all model sums currently on the server