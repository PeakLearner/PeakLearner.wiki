Requirements:
Linux server with podman installed
Basic linux knowledge

1. `git clone https://github.com/PeakLearner/PeakLearner.git`
2. `cd PeakLearner/`
3. `cp PeakLearnerTestConfig.cfg PeakLearner.cfg`
4. Modify configuration as needed, for more information see [here](https://github.com/PeakLearner/PeakLearner/wiki/util)
5. `podman build -t pl .`
6. `podman run --name PeakLearner -dp port:8080 pl`
For deployment on NAU's servers, I use this line
`podman run --name PeakLearner -dp 9004:8080 -v /www/rc.nau.edu/peaklearner/:/build/PeakLearner/jbrowse/jbrowse/data/ pl`



