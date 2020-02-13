
StratML Wizard Form & App. 

Integration documentation. 

This document explain the different types of artifacts and integration strategies for both the client side form and the server application. 

Artifacts and integration strategies.

The Wizard form is distributed in several formats.
1. As a plain client side XForm.
2. Java EE / Jakarta EE war archive.
3. Prepared Basex distribution (zip archive)

StratML Wizard/Form.

The StratML Wizard basic functionality can be used directly on a browser from the client side. This is the simplest way of integrate StratML on your system. Simply unpack the zip or clone the wizard from the repository. 
The form can download plans from a remote repository and send them to another. You can use the form to copy plans, store different versions, etc. 
Browser XSS protection and local XSLT filters: Browsers can prevent resource loading from local files and/or resources from servers on different servers/paths to the original resources. Some browsers require configuration to run Xslt transformations on local resources. 
In order to store plans you will need a REST or WEBDAV service. You only need a basic HTTP REST service to start storing and managing plans. REST services security can be configured with the usual HTTP acces rules, linked with an organization user repository, etc. Webdav services can also be exposed as operating systems resources. As an example you can expose a webdav as a windows drive letter quite easily (see references / WEBDAV).
The form is a good choice if you plan to implement a custom server side functionality or develop your own server side integration. The form server configuration (browse, load, .. server paths) is defined the data/form-config.xml. You only need to adjust the paths and implement your custom browsing functionality.  
<data>
  <file>en</file>
  <subform>dos</subform>
  <identifier></identifier>
  <source></source>
  <path>http://localhost:8984</path>
  <sourcedocument>http://localhost:8984/rest/data/template.xml</sourcedocument>
  <filename>/webdav/data/testfile.xml</filename>
  <page>0</page>
  <plan-load-path>http://localhost:8984/static/loadplan.htm</plan-load-path>
  <local-plan-path>http://localhost:8984/static/localplan.htm</local-plan-path>
  <browse-path>http://localhost:8984/static/browse.htm</browse-path>
</data>
 
In order to avoid XSS protection restriction in the browsers, it is recommended to add the form to the same server as the db / plans repository. 
Style customization. 
Form styles can be adjusted to match your corporative image. Style (colors and graphical details) Is located at css/format-style.css. Elements spacing and layout can be customized in the css/postion-style.css. For Xslt css customization check the XsltForms documentation (see references). 

Jakarta EE / Java EE War File.
We provide a basic server side functionality to explore plans, store, load, etc. The functionality is based on the basex.org NoSQL database and the Jakarta EE web platform (only servlet container required). You can deploy the war file to an existing Java EE infraestructure (Tomcat, Payara, Jboss WildFly, IBM Lyberty or websphere, etc.) or opt for the complete basex distribution described in the next point. 
Jakarta / Java EE security and access control can be configured in a declarative manner. You can integrate this type or artifacts easily with user repositories In LDAP, Relational databases or plain files. Also combination of rules can be applied to define read only, forbidden or updatable paths and resources for several groups in the same repository (check more details at https://jakarta.ee). 
Prepared Basex.org distribution (zip archive)
The StratML Form is also available as a pre-configured Basex.org zip file. This is the most convenient and easier distribution format. 
Steps.
1. Download the zip file.
2. Make sure you have a recent Java JDK installed and configured in your system.
3. Unzip the file and launch:
./basex/bin/basexhttp.bat 
(or .sh for bash systems)
4. Open the following url in your browser:
http://localhost:8984/static/Intro.xml
5. Start planning. 


Webdav protocol configuration. 
Many modern operating systems provide built-in client-side support for WebDAV (ej: https://docs.microsoft.com/en-us/iis/configuration/system.webserver/webdav/ )
Usually, stratml webdav resource will be available at:
http://localhost:8984/webdav

XSS browser protection/Blocking.
If you use the local resource, or you check or post plans to different servers, your XSS browser protection may interfere or block the operation. Usually, a hint of such problems can be checked at your browser developer console. 
Some browsers even prevent the use of Xslt transformations in local resources. Check on your browsers documentation how to disable Xslt or Xss rules on your browser. Usually, a start flag is required in order to disable XSS restrictions.




References.

Basex
www.basex.org

BaseX is a robust, high-performance XML database engine and a highly compliant XQuery 3.1 processor with full support of the W3C Update and Full Text extensions. It serves as excellent framework for building complex data-intensive web applications.

Jakarta EE  / Java EE
https://jakarta.ee

Open Source Cloud Native Java. Powered by participation, Jakarta EE is focused on enabling community-driven collaboration and open innovation for the cloud.


Webdav
https://en.wikipedia.org/wiki/WebDAV

Web Distributed Authoring and Versioning (WebDAV) is an extension of the Hypertext Transfer Protocol (HTTP) that allows clients to perform remote Web content authoring operations. WebDAV is defined in RFC 4918 by a working group of the Internet Engineering Task Force.
The WebDAV1 protocol provides a framework for users to create, change and move documents on a server. The most important features of the WebDAV protocol include the maintenance of properties about an author or modification date, namespace management, collections, and overwrite protection. Maintenance of properties includes such things as the creation, removal, and querying of file information. Namespace management deals with the ability to copy and move web pages within a server's namespace. Collections deal with the creation, removal, and listing of various resources. Lastly, overwrite protection handles aspects related to locking of files.

XSLTForms
Alain Couthures | http://www.agencexml.com
XForms to XHTML+Javascript (AJAX) conversion based on a unique XSL transformation. Suitable server-side (PHP) or client-side (Internet Explorer, Mozilla FireFox, Opera, Safari) browser treatement where an XSLT 1.0 engine is available 

X-XSS Header / XSS Protection
The HTTP X-XSS-Protection response header is a feature of Internet Explorer, Chrome and Safari that stops pages from loading when they detect reflected cross-site scripting (XSS) attacks. Although these protections are largely unnecessary in modern browsers when sites implement a strong Content-Security-Policy that disables the use of inline JavaScript ('unsafe-inline'), they can still provide protections for users of older web browsers that don't yet support CSP. 
https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-XSS-Protection