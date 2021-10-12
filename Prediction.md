The prediction system handles making penalty predictions for a contig given a feature vec. Built using cvglmnet

Prediction Routes:

runPrediction: Called from startServer.py, gathers all the features and model sums, then uses them to learn a prediction function.