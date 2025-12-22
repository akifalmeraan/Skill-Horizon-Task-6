# Skill-Horizon-Task-6
Android static anaysis

Purpose: To perform a static analysis on andrrrrroid and IOS applications to identify vulnerabilities, insecure configurations and risks.
Tools: MobSF(Mobile ecurity framework)

Downloaded android apk's 
Ran mobsf and perfromed static analysis 
Captured Security scores, informations, code analysis, database, hardcore secrets and other findings.


Tested: allsafe.apk
Findings:-Signature algorithm is vulnerable
v1 signature: True
v2 signature: True
v3 signature: False
v4 signature: False


android.permission.(READ_EXTERNAL_STORAGE)  dangerous 	read external storage contents 	Allows an application to read from external storage. 	
android.permission.(RECORD_AUDIO)        	  dangerous 	record audio 	Allows application to access the audio record path. 	
android.permission.(WRITE_EXTERNAL_STORAGE) dangerous 	read/modify/delete external storage contents 	Allows an application to write to external storage.



Network security:

SEVERITY (high)
Description:-
	high 	Domain config is insecurely configured to permit clear text traffic to these domains in scope. 


Certificate analysis:

SEVERITY: High
 	Application signed with a debug certificate. Production application must not be shipped with a debug certificate.

Open firebase database:
Severity:	high
The Firebase database at https://allsafe-8cef0.firebaseio.com/.json is exposed to internet without any authentication
Open the link to see exposed data.

Found id/password
 https://admin:password123@dev.infosecadventures.com
.



  
