TODO explain what part of the code needs to be modified to 

* edit display of labels, for example add user ID text "tdhock5@gmail.com" in addition to label type "peakStart"
* edit storage of labels, for example to store user ID who last modified label
* test storage and display of user ID for a label 
  * for a label with user ID "anonymous" or "not logged in" before having logged in
  * if I log in using tdhock5@gmail.com, then add a label, I would expect that lastModifiedBy="tdhock5@gmail.com" for that label
