1. Navigate to a directory you want the data to be downloaded, for example:  
`cd data/myawesomeexperiment`

2. Connect to FTP server, for example:  
`ftp -i  my.server.ac.uk` 

3. See what's inside:  
`ls`  
If you are connected to the right server, you should see a sequencing run you plan to download, eg. a bunch of files starting with SLX-1234... 
Usually, when downloading data from a sequencing core facility, all information needed to identify your samples are provided in a separate e-mail. 

4. Download the data:  
`mget SLX-1234*` 

5. Disconnect  
`bye`