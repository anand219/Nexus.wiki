    Steps 
   S.NO	
                               Steps to follow for implementation	
       Validate user 

        1	
            Make sure to Disable the monitoring alerts.
            (if nexus instance was configured under monitoring)	
Networking team

         2	
           Login servers UAT

           	
Make sure you are connected to VPN.

        3	
        Switch user as Chaldron , to run the below steps 
                            sudo su  chaldron
                       cd /tmp/
        wget https://sonatype-download.global.ssl.fastly.net/nexus/professional-bundle/nexus-professional-2.14.3-02-bundle.tar.gz 
      tar -xvf nexus-professional-2.14.3-02-bundle.tar.gz 
	
Chaldron
(Release Team)

       4	Copy the file from tmp folder.
                           cp -R /tmp/nexus-2.14.3-02/ /usr/local/sg/chaldron/	

Chaldron
(Release Team)

      5	
Stop the nexus services :- 
                          /etc/init.d/nexus stop  

Check the same in browser 

	
Chaldron
(Release Team)

         6	Start the nexus-2.14.2-01 
                 cd nexus-2.14.3-02/bin
                 sh nexus start  
                  tail -f wrapper.log
Validate the same in browser 

Chaldron
(Release Team)

         7	
Stop the nexus 
                                   cd nexus-2.14.3-02/bin
                                  sh nexus stop  
                                  rm -rf wrapper.log 

   Validate the same in browser

Chaldron
(Release Team)

       8	Remove the symlink folder 

                                   rm -rf nexus-professional 
 	
Chaldron
(Release Team)

       9	Take backup of the file nexus.properties from nexus 2.14.2 and change the text in the line numbers 19,22,26 and save it. 
                      (19) application-port=8087
                      (22) nexus-webapp-context-path=/
                      (26) nexus-work=/usr/local/sonatype-work/nexus 
     	

Chaldron
(Release Team)

     10	Create the symlink of nexus-2.14.2 
     sudo ln -s  nexus-2.14.3-02/ /usr/local/sg/chaldron/nexus-professional 
	
Chaldron
(Release Team)

    11	Start the nexus services :- 
                          /etc/init.d/nexus start  
                       cd /usr/local/sg/chaldron/nexus-professional/logs
                        tail -f wrapper.log
	

Chaldron
(Release Team)

    12 	  For validating check the URL below  
                    http:hostname:8087/#welcome 
  	
Chaldron
(Release Team)

   13 	     
          Enable the monitoring alerts.	
Networking team

Rollback steps 
Steps
S.NO	
                         Steps to follow for implementation	
Validate user

   1	 Stop the nexus services :- 
                          /etc/init.d/nexus stop  
Remove the symlink folder 
                                   rm -rf nexus-professional nexus-professional 	Chaldron
(Release Team)

   2	Create the symlink of nexus-2.11.1 
     sudo ln -s  nexus-2.11.2-01/ /usr/local/sg/chaldron/nexus-professional 
      
	Chaldron
(Release Team)
 
   3 	Start the nexus services :- 
                          /etc/init.d/nexus start  
                       cd /usr/local/sg/chaldron/nexus-professional/logs
                        tail -f wrapper.log
	Chaldron
(Release Team)

