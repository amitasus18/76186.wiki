#1
1. Initiate VN_Lib, make the repository of npm audit vulnerabilities that keeps track of base set of protocols ensuring:
	a) The Code avoids repository secrets to the npm registry
	b) Enforcing the lockfile which contains the mapping of the setups in encrypted form.
	c) Ensuring robust execution of runscripts
	d) Health checkup/monitoring.
	e) Audit for vulnerabilities in open source dependencies
	f) Auto scanning the vulnerabilities with Severity Index.
2. Resilience Engine- Autorun Resilience Engine to prevent vulnerabilities reported by npm audit.

#2
a.	Trigger code in the .htaccess file or any basic configuration file from http://localhost:8081 to http://localhost:8888 or embed the script for url redirection.
 or
b.	Bind the DNS entry or/and parralely write a rule in the firewall or NGFW(Next Generation Firewall) for auto-redirection to http://localhost:8888

#3. 
Write Web Services for GeoCoding API for generating the CMNTY_HLTH_SERV_AREA_CODE


function rCMNTY_Code(platform) {
        var geo_coder = platform.getGeocodingService();  
    var pro = coord.lati + ',' + coord.long;
        var rGeocodingParameters = {
        pro: pro,
        mode: 'retrieveAddresses',
        maxresults: '2',            
        additionaldata: 'IncludeShapeLevel,country'      
    };

    geocoder.rCMNTY_Code (
        rGeocodingParameters,
        onSuccess,
        onError
    );
}

#4. 
Ensure the Standard protocol for writing the NPM Test code as per following steps:
a) Create a directory in your package root.
b) Define test directory in package descriptor under directories section.
c) Define test script in package descriptor under scripts section.
d) Define dependency on this package
Store all api's on base directory/api folder, push the content to Test Server and run the Unit Test on Testing Server.

#5. 
1) Ensure that the code repository is maintained.
2) Automate the build.
3) Make the build to execute in self-testing mode.
4) Commits to the baseline by everyone on the team.
5) Ensuring every commit to the baseline should be built.
6) Clone the production environment and test there.
7) Ensure the boundaries conditions are in line with the requirement.

#6. 
Create the FSS(File Storage System) to automate the process of updating files located in the directory ‘/pg_data’ from ‘bind mount’ to ‘docker volume’. 
FCS Enginer, to ensure that the new persistent docker is created and trace logs are maintained to do the trail back.

#7 Diagrammatic representation of #1-#6
![Diagrammatic Representation Steps 1 to 6](C:\Users\Administrator\Desktop\Diagram.png)


Step 1: Client Application.
Step 2: URL Redirect Prompt.
Step 3: Prod Server (Bidirectional with step 2).
Step 4: Web Services for GeoCoding API (bidirectional with Prod Server).
Step 5: File Storage System Engine(bidirectional with GeoCoding API).
Step 6: Return parameter for CMNTY_HLTH_SERV_AREA_CODE.
Step 7: Test Server taking inputs from Prod bidirectional.
Step 8: The last step is in sync with all above steps.
a.	Authorization
b.	Authentication
c.	Accuracy and Control
d.	Audit
 

#8 
1. Creating Read Me file ensuring the Purpose, Mandatory pre-requisites, As is and To Be solution. 
2. Pictorial representation of the File Architecture with logs files earmarked with flags.
3) Standard As is File Names/paths/versioning on Application front with user rights for authentications, authorization etc.
4) Mentioning the severity level of every file.
5) Dependency on Folders and applications.
6) Standard operating guidelines to be followed for ensuring Network checks, Bandwidth of application primarily health status, hits on site etc.
7) Ensuring deployment of security policies with Zero Trust Security at Server level and End point machines. With AI and predictive analysis of the threats and tuning the security with preventive measures.

