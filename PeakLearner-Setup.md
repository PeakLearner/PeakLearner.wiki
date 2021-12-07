## Development

### Web Server Setup
1. `git clone https://github.com/PeakLearner/PeakLearner.git`
2. `cd PeakLearner/`
3. `mkdir bin`
4. `cd bin/`
5. `wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64.v385/bigWigSummary`
6. `sudo chmod a+x bigWigSummary`
7. `cd ..`
8. `sudo apt update && sudo apt install samtools libdb5.3-dev`
9. `python3 -m venv venv/`
10. `source venv/bin/activate`
11. `pip install -U pip`
12. `pip install numpy==1.20.3` - Needs to be done before installing requirements due to numpy quirks
13. `pip install -r requirements.txt` - Installs Python Requirements
14. `cd jbrowse/jbrowse`
15. `./setup.sh`
16. `cd ../../`
17. `python3 startServer.py`


If using ubuntu version > 18.04, run
`sudo apt-get install -y wget && wget http://archive.ubuntu.com/ubuntu/pool/universe/g/gcc-6/libgfortran3_6.4.0-17ubuntu1_amd64.deb && sudo dpkg-deb -c libgfortran3_6.4.0-17ubuntu1_amd64.deb && sudo dpkg-deb -R libgfortran3_6.4.0-17ubuntu1_amd64.deb / && sudo rm -rf ./libgfortran3_6.4.0-17ubuntu1_amd64.deb /DEBIAN`

Optional data restore steps
- folder is jbrowse/jbrowse/data on webapps.ac.nau.edu
- Backups are stored in /www/rc.nau.edu/peaklearner/backups
- I suggest running tar -cvf 2021-XX-XX.tar.gz 2021-XX-XX/ on the web server.
- The files specifically need to be in jbrowse/jbrowse/data, however the folder needs to be named db.
- copy the file using scp to jbrowse/jbrowse/data
- scp user:webapps.ac.nau.edu:/www/rc.nau.edu/peaklearner/backups/2021-XX-XX.tar.gz .
- tar -xvf 2021-XX-XX.tar.gz && mv 2021-XX-XX/ db/
- and you should be good to go.

How to resolve Error message(s): Could not load reference sequence definitions. RequestError: Unable to load http://localhost:8080/Public/H3K4me3_TDH_ENCODE/data/seq/refSeqs.json status: 404. There are files in jbrowse/jbrowse/data/genomes/hg19.


### Compute Engine Setup
1. `git clone https://github.com/PeakLearner/PeakLearner.git`
2. `cd PeakLearner/`
3. `mkdir bin`
4. `cd bin/`
5. `wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64.v385/bigWigToBedGraph`
6. `sudo chmod a+x bigWigToBedGraph`
7. `cd ../server/`
8. `sudo apt install r-base`
9. `sudo Rscript -e 'install.packages("data.table")'`
10. `python3 run.py - This will generate the intial config`
Setup PeakLearnerSlurm.cfg, for more information see the configuration section

## Production

See [Web Server Deployment](./Web-Server-Deployment) and [Compute Engine Deployment](./Compute-Engine-Deployment)
