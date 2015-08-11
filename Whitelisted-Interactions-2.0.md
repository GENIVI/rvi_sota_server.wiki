## <a name='TOC'>List of whitelisted interactions per boundary</a>

1. [B1](#b-1) Web Browser - Web Server
    - [B1-WL-1](#b1-wl-1) Web Server sends index.html page to Web Browser.
    - [B1-WL-2](#b1-wl-2) Web Server sends Javascript scripts linked in index.html to Web Browser.
    - [B1-WL-3](#b1-wl-3) Web Server sends CSS stylesheets linked in index.html to Web Browser.
    - [B1-WL-4](#b1-wl-4) Web Browser sends new VIN to Web Server.
    - [B1-WL-5](#b1-wl-5) Web Browser sends new campaign to Web Server.
    - [B1-WL-6](#b1-wl-6) Web Browser sends new filter data to Web Server.
    - [B1-WL-7](#b1-wl-7) Web Browser sends filter-to-package association to Web Server.
    - [B1-WL-8](#b1-wl-8) Web Browser sends Queue Package Request to Web Server.
    - [B1-WL-9](#b1-wl-9) Web Server sends login page and assets to Web Browser.
    - [B1-WL-10](#b1-wl-10) Web Browser sends login credentials to Web Server.
    - [B1-WL-11](#b1-wl-11) Web Server sends session cookie to Web Browser.
    - [B1-WL-12](#b1-wl-12) Web Browser sends session cookie to Web Server.
    - [B1-WL-13](#b1-wl-13) Web Server sends a redirection to login page for unauthenticated users.
    - [B1-WL-14](#b1-wl-14) Web Server sends a redirection back to the last requested page for authenticated users.
    - [B1-WL-15](#b1-wl-15) Web Browser sends a request for an Admin GUI resource to Web Server, along with a session cookie.
    - [B1-WL-16](#b1-wl-16) Web Server sends Admin GUI resource HTML and associated assets to Web Browser.
    - [B1-WL-17](#b1-wl-17) Web Server sends a redirection to the login page for unauthenticated users.
    - [B1-WL-18](#b1-wl-18) Web Browser sends a List Queue Package Request to Web Server.


2. [B2](#b-2) Web Server - SOTA Core
    - [B2-WL-1](#b2-wl-1) Web Server sends new package data to SOTA Core.
    - [B2-WL-2](#b2-wl-2) Web Server sends new VIN to SOTA Core.
    - [B2-WL-3](#b2-wl-3) Web Server sends new campaign data to SOTA Core.
    - [B2-WL-4](#b2-wl-4) Web Server sends Queue Package Request to SOTA Core.
    - [B2-WL-5](#b2-wl-5) Web Server sends List Queue Package Request to SOTA Core.


3. [B3](#b-3) Web Server - External Resolver
    - [B3-WL-1](#b3-wl-1) Web Server sends new package data to External Resolver.
    - [B3-WL-2](#b3-wl-2) Web Server sends new VIN to External Resolver.
    - [B3-WL-3](#b3-wl-3) Web Server sends filter-to-package association to External Resolver.
    - [B3-WL-4](#b3-wl-4) Web Server sends new filter data to External Resolver.


3. [B4](#b-4) SOTA Core - SOTA Core Database
    - [B4-WL-1](#b4-wl-1) SOTA Core persists new VIN to SOTA Core Database.
    - [B4-WL-2](#b4-wl-2) SOTA Core persists new package data to SOTA Core Database.
    - [B4-WL-3](#b4-wl-3) SOTA Core looks-up Package ID in SOTA Core Database.
    - [B4-WL-4](#b4-wl-4) SOTA Core looks-up Updates in SOTA Core Database.


4. [B5](#b-5) SOTA Core - External Resolver
    - [B5-WL-1](#b5-wl-1) SOTA Core sends Resolve VIN Request to External Resolver.


5. [B6](#b-6) External Resolver - External Resolver Database
    - [B6-WL-1](#b6-wl-1) External Resolver persists new VIN to External Resolver Database.
    - [B6-WL-2](#b6-wl-2) External Resolver persists new package data to External Resolver Database.
    - [B6-WL-3](#b6-wl-3) External Resolver persists new filter data to External Resolver Database.
    - [B6-WL-4](#b6-wl-4) External Resolver persists filter-to-package association to External Resolver Database.
    - [B6-WL-5](#b6-wl-5) External Resolver looks-up Package ID filters in External Resolver Database.
    - [B6-WL-6](#b6-wl-6) External Resolver looks-up VIN in External Resolver Database.
    - [B6-WL-7](#b6-wl-7) External Resolver looks-up Package Dependencies in External Resolver Database.


6. [B7](#b-7) SOTA Core - RVI Node Server
    - [B7-WL-1](#b7-wl-1) SOTA Core sends Software Update Metadata for VIN to RVI Node Server.
    - [B7-WL-2](#b7-wl-2) SOTA Core sends "Software Update Available" notification to RVI Node Server.
    - [B7-WL-3](#b7-wl-3) RVI Node Server sends "Initiate Software Download" notification to SOTA Core.
    - [B7-WL-4](#b7-wl-4) SOTA Core sends "Start Download" notification to RVI Node Server.
    - [B7-WL-5](#b7-wl-5) SOTA Core sends lowest numbered data block to RVI Node Server.
    - [B7-WL-6](#b7-wl-6) SOTA Core sends "Finalize Download" notification to RVI Node Server.
    - [B7-WL-7](#b7-wl-7) RVI Node Server sends Install Report to SOTA Core.

7. [B8](#b-8) RVI Node Server - RVI Node Client
    - [B8-WL-1](#b8-wl-1) RVI Node Server sends "Software Update Available" notification to RVI Node Client.
    - [B8-WL-2](#b8-wl-2) RVI Node Server sends "Start Download" notification to RVI Node Client.
    - [B8-WL-3](#b8-wl-3) RVI Node Server sends lowest numbered data block to RVI Node Client.
    - [B8-WL-4](#b8-wl-4) RVI Node Server sends "Finalize Download" notification to RVI Node Client.
    - [B8-WL-5](#b8-wl-5) RVI Node Client sends Install Report to RVI Node Server.

8. [B9](#b-9) RVI Node Client- SOTA Client
    - [B9-WL-1](#b9-wl-1) RVI Node Client sends "Software Update Available" notification to SOTA Client.
    - [B9-WL-2](#b9-wl-2) RVI Node Client sends "Initiate Software Download" notification to RVI Node Server.
    - [B9-WL-3](#b9-wl-3) RVI Node Client sends "Start Download" notification to SOTA Client.
    - [B9-WL-4](#b9-wl-4) RVI Node Client sends lowest numbered data block to SOTA Client.
    - [B9-WL-5](#b9-wl-5) RVI Node Client sends "Finalize Download" notification to SOTA Client.
    - [B9-WL-6](#b9-wl-6) SOTA Client sends Install Report to RVI Node Client.

9. [B10](#b-10) SOTA Client - Software Loading Manager
    - [B10-WL-1](#b10-wl-1) SOTA Client sends "Software Update Available" notification to Software Loading Manager.
    - [B10-WL-2](#b10-wl-2) Software Loading Manager sends "Initiate Software Download" notification to SOTA Client.
    - [B10-WL-3](#b10-wl-3) SOTA Client sends "Initiate Software Download" notification to RVI Node Client.
    - [B10-WL-4](#b10-wl-4) SOTA Client sends "Start Download" notification to Software Loading Manager.
    - [B10-WL-5](#b10-wl-5) SOTA Client sends lowest numbered data block to Software Loading Manager.
    - [B10-WL-6](#b10-wl-6) Software Loading Manager sends Install Report to SOTA Client.

10. [B11](#b-11) Charging & Billing API - SOTA Core

11. [B12](#b-12) Logistics & Provisioning API - SOTA Core



## <a name="b-1">[B-1](#) Web Browser - Web Server</a>

### <a name="b1-wl-1">[B1-WL-1](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-1) Web Server sends index.html page to Web Browser</a>

The Web Server can send the index.html file to the Web Browser, over HTTP on port 80.

   * Upon the Web Browser's request for /index.html, the Web Server will respond with the index.html HTML file and a 200 status code.
   * Upon the Web Browser's request for another HTML file, the Web Server will respond with a response with 409 status code.

### <a name="b1-wl-2">[B1-WL-2](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-2) Web Server sends Javascript scripts linked in index.html to Web Browser</a>

The Web Server can send the Javascript scripts linked in index.html to the Web Browser over HTTP on port 80.

   * Upon the Web Browser's request, the Web Server will respond with the Javascript files linked in and a 200 status code.
   * Upon the Web Browser's request for an unknown or not approved Javascript script, the Web Server will respond with a response with 409 status code.

### <a name="b1-wl-3">[B1-WL-3](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-3) Web Server sends CSS stylesheets linked in index.html to Web Browser</a>

The Web Server can send the CSS Stylesheet files linked in index.html to the Web Browser over HTTP on port 80.

   * Upon the Web Browser's request, the Web Server will respond with the CSS Stylesheet files linked in and a 200 status code.
   * Upon the Web Browser's request for an unknown or not approved CSS Stylesheet file, the Web Server will respond with a response with 409 status code.

### <a name="b1-wl-4">[B1-WL-4](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-4) Web Browser sends new VIN to Web Server</a>

The Web Browser can send new VIN data to the Web Server that conform to the VIN standard (17 digits long, only capital letters and numbers), using JSON over HTTP on port 80.

   * Upon the Web Browser's request, the Web Server can start a new VIN insertion process and if a new database entry is created, it will respond with a 'Row Inserterd' message in the response body and a 200 status code.
   * Upon the Web Browser's request, the Web Server can start a new VIN insertion process and if a database entry already exists, it will respond with a 'VIN alread exists' message in the response body and a 409 status code.

### <a name="b1-wl-5">[B1-WL-5](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-5) Web Browser sends new campaign data to Web Server</a>

The Web Browser can send new a Campaign (Package ID, Priority, Start Time, End Time) to the Web Server using JSON over HTTP on port 80.

   * Upon the Web Browsers's request, the Web Server can look for the Package ID lookup process and if the Package exists, it will respond with a 'Campaign created' message in the response body and a 200 status code.
   * Upon the Web Browsers's request, the Web Server can lookup for the Package ID, and if the Package does not exist, it will respond with a 'Unknown Package ID' message in the response body and a 404 status code.

### <a name="b1-wl-6">[B1-WL-6](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-6) Web Browser sends new filter data to Web Server</a>

The Web Browser can send a new Filter's data to the Web Server using JSON over HTTP on port 80.

   * Upon the Web Browser's request, the Web Server can start a new Filter insertion process and if a new database entry is created, it will respond with a 'Row Inserted' message in the response body and a 200 status code.
   * Upon the Web Browser's request, the Web Server can start a new Filter insertion process and if a database entry already exists, it will respond with a 'Filter already exists' message in the response body and a 409 status code.

### <a name="b1-wl-7">[B1-WL-7](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-7) Web Browser sends filter-to-package association to Web Server</a>

The Web Browser can send a new association between a Filter and a Package to the Web Server using JSON over HTTP on port 80.

   * Upon the Web Browser's request, the Web Server can start a new Filter/Package association insertion process and if a new database entry is created, it will respond with a 'Row Inserted' message in the response body and a 200 status code.
   * Upon the Web Browser's request, the Web Server can start a new Filter/Package association insertion process and if a database entry already exists, it will respond with a 'Filter/Package association already exists' message in the response body and a 409 status code.

### <a name="b1-wl-8">[B1-WL-8](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-8) Web Browser sends Queue Package Request to Web Server</a>

The Web Browser can send a Queue Package Request [Package ID, Priority, Date/Time Interval] to the Web Server using JSON over HTTP on port 80.

   * Upon the Web Browser's request, the Web Server can start a Queue Package Request process and if a request is processed without errors, it will respond with a unique Install Request ID in the response body and a 200 status code.
   * Upon the Web Browser's request, the Web Server can start a Queue Package Request process and if the given package ID is not found, it will respond with a 'Package ID does not exist' message in the response body and a 404 status code.
   * Upon the Web Browser's request, the Web Server can start a Queue Package Request process and if no filters are associated with the package, it will respond with a 'No filters associated with package' message in the response body and a 404 status code.

### <a name="b1-wl-9">[B1-WL-9](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-9) Web Server sends login page and assets to Web Browser</a>

   * Upon receiving unauthenticated request from Web Browser, Web Server sends login page HTML and assets over HTTPS (port 443) to Web Browser.

### <a name="b1-wl-10">[B1-WL-10](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-10) Web Browser sends login credentials to Web Server</a>

   * When user enters and submit credentials in Web Browser, Web Browser sends the credentials to Web Server over HTTPS POST (port 443),
   * If the credentials are valid, Web Server sends Admin GUI page content and session cookie to Web Browser over HTTPS (port 443)
   * If the credentials are invalid, Web Server sends Access Denied (HTTP 401) to Web Browser over HTTPS (port 443)

### <a name="b1-wl-11">[B1-WL-11](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-11) Web Server sends session cookie to Web Browser</a>

   * In response to a request from a Web Browser, Web Server may include an HTTP Cookie to establish a session

### <a name="b1-wl-12">[B1-WL-12](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-12) Web Browser sends session cookie to Web Server</a>

   * When requesting resources from Web Server, Web Browser may include any locally stored HTTP Cookie associated with the Admin GUI domain

### <a name="b1-wl-13">[B1-WL-13](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-13) Web Server sends a redirection to login page for unauthenticated users</a>

   * In response to HTTPS (port 443) requests from a Web Browser, the Web Server may send HTTPS 301 redirect responses to unauthenticated clients

### <a name="b1-wl-14">[B1-WL-14](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-14) Web Server sends a redirection back to the last requested page for authenticated users</a>

   * In response to HTTPS (port 443) requests from a Web Browser that include valid login credentials, the Web Server may send an HTTPS 301 response to authenticated clients for protected resources.

### <a name="b1-wl-15">[B1-WL-15](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-15) Web Browser sends a request for an Admin GUI resource to Web Server, along with a session cookie</a>

   * Web Browser may send HTTPS (port 443) requests to Web Server on behalf of user for protected Admin GUI resources
   * Requests may include any locally stored Cookies associated with the Admin GUI Domain

### <a name="b1-wl-16">[B1-WL-16](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-16) Web Server sends Admin GUI resource HTML and associated assets to Web Browser</a>

   * In response to authenticated HTTPS (port 443) requests from Web Browser for protected Admin GUI resources, Web Server may send back associated HTML and resources to render resource details and necessary hyperlinks, JavaScript code, assets, etc. to Web Browser.

### <a name="b1-wl-17">[B1-WL-17](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-17) Web Server sends a redirection to the login page for unauthenticated users</a>

   * In response to unauthenticated HTTPS (port 443) requests from Web Browser, Web Server may send an HTTPS 301 response to direct Web Browser to login page

### <a name="b1-wl-18">[B1-WL-18](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b1-wl-18) Web Browser sends a List Queue Package Request to Web Server</a>

The Web Browser can send a List Queue Package Request {[Package ID, Priority, Date/Time Interval], [...]} to the Web Server using JSON over HTTP on port 80.

   * Upon the Web Browser's request, the Web Server can start a List Queue Package Request process and if a request is processed without errors, it will respond with a unique Install Request ID in the response body and a 200 status code.
   * Upon the Web Browser's request, the Web Server can start a List Queue Package Request process and if the given package ID is not found, it will respond with a 'Package ID does not exist' message in the response body and a 404 status code.
   * Upon the Web Browser's request, the Web Server can start a List Queue Package Request process and if no filters are associated with the one of the packages, it will respond with a 'No filters associated with package' message in the response body and a 404 status code.


## <a name="b-2">[B-2](#) Web Server - SOTA Core</a>

### <a name="b2-wl-1">[B2-WL-1](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b2-wl-1) Web Server sends new package data to SOTA Core</a>

The Web Server can send the new package data to the SOTA Core using JSON over HTTP on port 80.

   * Upon the Web Server's request, SOTA Core can start a new Package insertion process and if a new database entry is created, it will respond with a 'Row Inserted' message in the response body and a 200 status code.
   * Upon the Web Server's request, SOTA Core can start a new Package insertion process and if a database entry already exists, it will respond with a 'VIN already exists' message in the response body and a 409 status code.

### <a name="b2-wl-2">[B2-WL-2](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b2-wl-2) Web Server sends new VIN to SOTA Core</a>

The Web Server can send the VINs data to the SOTA Core using JSON over HTTP on port 80.

   * Upon the Web Server's request, SOTA Core can start a new VIN insertion process and if a new database entry is created, it will respond with a 'Row Inserted' message in the response body and a 200 status code.
   * Upon the Web Server's request, SOTA Core can start a new VIN insertion process and if a database entry already exists, it will respond with a 'VIN already exists' message in the response body and a 409 status code.

### <a name="b2-wl-3">[B2-WL-3](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b2-wl-3) Web Server sends new campaign data to SOTA Core</a>

The Web Server can send new a Campaign (Package ID, Priority, Start Time, End Time) to SOTA Core using JSON over HTTP on port 80.

   * Upon the Web Server's request, SOTA Core can look for the Package ID lookup process and if the Package exists, it will respond with a 'Campaign created' message in the response body and a 200 status code.
   * Upon the Web Server's request, SOTA Core can lookup for the Package ID, and if the Package does not exist, it will respond with a 'Unknown Package ID' message in the response body and a 404 status code.

### <a name="b2-wl-4">[B2-WL-4](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b2-wl-4) Web Server sends Queue Package Request to SOTA Core</a>

The Web Server can send a Queue Package Request [Package ID, Priority, Date/Time Interval] to the SOTA Core using JSON over HTTP on port 80.

   * Upon the Web Server's request, Core can start a Queue Package Request process and if a request is processed without errors, it will respond with a unique Install Request ID in the response body and a 200 status code.
   * Upon the Web Server's request, Core can start a Queue Package Request process and if the given package ID is not found, it will respond with a 'Package ID does not exist' message in the response body and a 404 status code.
   * Upon the Web Browser's request, the Web Server can start a Queue Package Request process and if no filters are associated with the package, it will respond with a 'No filters associated with package' message in the response body and a 404 status code.

### <a name="b2-wl-5">[B2-WL-5](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b2-wl-5) Web Server sends a List Queue Package Request to SOTA Core</a>

The Web Server can send a List Queue Package Request {[Package ID, Priority, Date/Time Interval], [...]} to SOTA Core using JSON over HTTP on port 80.

   * Upon the Web Server's request, SOTA Core can start a List Queue Package Request process and if a request is processed without errors, it will respond with a unique Install Request ID in the response body and a 200 status code.
   * Upon the Web Server's request, SOTA Core can start a List Queue Package Request process and if the given package ID is not found, it will respond with a 'Package ID does not exist' message in the response body and a 404 status code.
   * Upon the Web Server's request, SOTA Core can start a List Queue Package Request process and if no filters are associated with the one of the packages, it will respond with a 'No filters associated with package' message in the response body and a 404 status code.


## <a name="b-3">[B-3](#) Web Server - External Resolver</a>

### <a name="b3-wl-1">[B3-WL-1](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b3-wl-1) Web Server sends new package data to External Resolver</a>

The Web Server can send new Package data to the External Resolver using JSON over HTTP on port 80.

   * Upon the Web Server's request, the External Resolver can start a new Package insertion process and if a new database entry is created, it will respond with a 'Row Inserted' message in the response body and a 200 status code.
   * Upon the Web Server's request, the External Resolver can start a new Package insertion process and if a database entry already exists, it will respond with a 'VIN already exists' message in the response body and a 409 status code.

### <a name="b3-wl-2">[B3-WL-2](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b3-wl-2) Web Server sends new VIN to External Resolver</a>

The Web Server can send new VINs to the External Resolver using JSON over HTTP on port 80.

   * Upon the Web Server's request, the External Resolver can start a new VIN insertion process and if a new database entry is created, it will respond with a 'Row Inserted' message in the response body and a 200 status code.
   * Upon the Web Server's request, the External Resolver can start a new VIN insertion process and if a database entry already exists, it will respond with a 'VIN already exists' message in the response body and a 409 status code.

### <a name="b3-wl-3">[B3-WL-3](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b3-wl-3) Web Server sends filter-to-package association to External Resolver</a>

The Web Server can send a new association between a Filter and a Package to the External Resolver using JSON over HTTP on port 80.

   * Upon the Web Server's request, the External Resolver can start a new Filter/Package association insertion process and if a new database entry is created, it will respond with a 'Row Inserted' message in the response body and a 200 status code.
   * Upon the Web Server's request, the External Resolver can start a new Filter/Package association insertion process and if a database entry already exists, it will respond with a 'Filter/Package association already exists' message in the response body and a 409 status code.
   * Upon the Web Server's request, the External Resolver can start a new Filter/Package association insertion process and if the Filter does not exist, it will respond with a 'Filter label does not exist' message in the response body and a 404 status code.
   * Upon the Web Server's request, the External Resolver can start a new Filter/Package association insertion process and if the Package does not exist, it will respond with a Package ID does not exist' message in the response body and a 404 status code.

### <a name="b3-wl-4">[B3-WL-4](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b3-wl-4) Web Server sends new filter data to External Resolver</a>

The Web Server can send a new Filter's data to the External Resolver using JSON over HTTP on port 80.

   * Upon the Web Server's request, the External Resolver can start a new Filter insertion process and if a new database entry is created, it will respond with a 'Row Inserted' message in the response body and a 200 status code.
   * Upon the Web Server's request, the External Resolver can start a new Filter insertion process and if a database entry already exists, it will respond with a 'Filter already exists' message in the response body and a 409 status code.
   * Upon the Web Server's request, the External Resolver can start a new Filter insertion process and if the Filter expression fails validation, it will respond with a 'Filter failed validation' message in the response body and a 406 status code.



## <a name="b-4">[B-4](#) SOTA Core - SOTA Core Database</a>

### <a name="b4-wl-1">[B4-WL-1](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b4-wl-1) SOTA Core persists new VIN to SOTA Core Database</a>

SOTA Core can persist new VIN data to the SOTA Core Database in the Database Server over TCP on port 3306.

   * If SOTA Core authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new VIN data and if a new database entry is created, it will respond with a 'Success' message.
   * If SOTA Core authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new VIN data and if the VIN already exists, it will respond with a 'Record exists' message.
   * If SOTA Server does not authenticate successfully due to incorrect Username/Password credentials against the Database Server, the Database Server should reject the connection.

### <a name="b4-wl-2">[B4-WL-2](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b4-wl-2) SOTA Core persists new package data to SOTA Core Database</a>

SOTA Core can persist new package data to the SOTA Core Database in the Database Server over TCP on port 3306.

   * If SOTA Core authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new Package data and if a new database entry is created, it will respond with a 'Success' message.
   * If SOTA Core authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new Package data and if the Package already exists, it will respond with a 'Record exists' message.
   * If SOTA Server does not authenticate successfully due to incorrect Username/Password credentials against the Database Server, the Database Server should reject the connection.

### <a name="b4-wl-3">[B4-WL-3](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b4-wl-3) SOTA Core looks-up Package ID in SOTA Core Database</a>

SOTA Core can perform a lookup operation for a Package ID in the SOTAServer database in the Database Server over TCP on port 3306.

   * If SOTA Core authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform a SELECT operation with the given Package ID and if an entry is found, it will respond with the Package's data.
   * If SOTA Core authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an SELECT operation with the given Package ID and if no entry is found, it will respond with a 'Record does not exists' message.
   * If SOTA Server does not authenticate successfully due to incorrect Username/Password credentials against the Database Server, the Database Server should reject the connection.

### <a name="b4-wl-4">[B4-WL-4](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b4-wl-4) SOTA Core looks-up Updates in SOTA Core Database</a>

SOTA Core can perform a lookup operation for an Update in the SOTAServer database in the Database Server over TCP on port 3306.

   * If SOTA Core authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform a SELECT operation with the given Update ID and if an entry is found, it will respond with the Package's data.
   * If SOTA Core authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an SELECT operation with the given Update ID and if no entry is found, it will respond with a 'Record does not exists' message.
   * If SOTA Server does not authenticate successfully due to incorrect Username/Password credentials against the Database Server, the Database Server should reject the connection.


## <a name="b-5">[B-5](#) SOTA Core - External Resolver</a>

### <a name="b5-wl-1">[B5-WL-1](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b5-wl-1) SOTA Core sends Resolve VIN Request to External Resolver</a>

SOTA Core can send a Resolve VIN request to the External Resolver using JSON over HTTP on port 80.

   * Upon the SOTA Core's request, the External Resolver can resolve the dependencies for all VINs involved and if the request is processed without errors, it will respond with the subset of all VINs that passed all filters in the response body and a 200 status code.
   * Upon SOTA Core's request, the External Resolver can resolve the dependencies for all VINs involved and if no filters are associated with the package, it will respond with a 'No filters associated with package' message in the response body and a 404 status code.


## <a name="b-6">[B-6](#) External Resolver - External Resolver Database</a>

### <a name="b6-wl-1">[B6-WL-1](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b6-wl-1) External Resolver persists new VIN to External Resolver Database</a>

The External Resolver can persist new VIN data to the External Resolver database in the Database Server over TCP on port 3306.

   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new VIN data and if a new database entry is created, it will respond with a 'Success' message.
   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new VIN data and if the VIN already exists, it will respond with a 'Record exists' message.
   * If the External Resolver does not authenticate successfully due to incorrect Username/Password credentials against the Database Server, the Database Server should reject the connection.

### <a name="b6-wl-2">[B6-WL-2](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b6-wl-2) External Resolver persists new package data to External Resolver Database</a>

The External Resolver can persist new Package data to the External Resolver database in the Database Server over TCP on port 3306.

   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new Package data and if a new database entry is created, it will respond with a 'Success' message.
   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new Package data and if the Package already exists, it will respond with a 'Record exists' message.
   * If the External Resolver does not authenticate successfully due to incorrect Username/Password credentials against the Database Server, the Database Server should reject the connection.

### <a name="b6-wl-3">[B6-WL-3](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b6-wl-3) External Resolver persists new filter data to External Resolver Database</a>

The External Resolver can persist a new Filter to the Resolver database in the Database Server over TCP on port 3306.

   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new Filter data and if a new database entry is created, it will respond with a 'Success' message.
   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new Filter data and if the Filter already exists, it will respond with a 'Record exists' message.
   * If the External Resolver does not authenticate successfully due to incorrect Username/Password credentials against the Database Server, the Database Server should reject the connection.

### <a name="b6-wl-4">[B6-WL-4](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b6-wl-4) External Resolver persists filter-to-package association to External Resolver Database</a>

The External Resolver can persist a new Filter/Package association to the External Resolver database in the Database Server over TCP on port 3306.

   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new Filter/Package association and if a new database entry is created, it will respond with a 'Success' message.
   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new Filter/Package association and if the Filter/Package association already exists, it will respond with a 'Record exists' message.
   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new Filter/Package association and if the Filter does not exist exist, it will respond with a 'Filter does not exist' error message.
   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an INSERT operation with the new Filter/Package association and if the Package does not exist exist, it will respond with a 'Package does not exist' error message.
   * If the External Resolver does not authenticate successfully due to incorrect Username/Password credentials against the Database Server, the Database Server should reject the connection.

### <a name="b6-wl-5">[B6-WL-5](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b6-wl-5) External Resolver looks-up Package ID filters in External Resolver Database</a>

The External Resolver can perform a lookup operation for all filters associated with a Package ID to the Resolver database in the Database Server over TCP on port 3306.

   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform a SELECT operation for all filters associated with the given Package ID and if one or more entries are found, it will respond with the Filters' data.
   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an SELECT operation for all filters associated with the given Package ID and if no entry is found, it will respond with a 'Record does not exists' message.
   * If SOTA Server does not authenticate successfully due to incorrect Username/Password credentials against the Database Server, the Database Server should reject the connection.

### <a name="b6-wl-6">[B6-WL-6](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b6-wl-6) External Resolver looks-up VIN in External Resolver Database</a>

The External Resolver can perform a lookup operation for a VIN to the Resolver database in the Database Server over TCP on port 3306.

   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform a SELECT operation with the given VIN and if an entry is found, it will respond with the VIN's data.
   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an SELECT operation with the given VIN and if no entry is found, it will respond with a 'Record does not exists' message.
   * If SOTA Server does not authenticate successfully due to incorrect Username/Password credentials against the Database Server, the Database Server should reject the connection.

### <a name="b6-wl-7">[B6-WL-7](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b6-wl-7) External Resolver looks-up Package Dependencies in External Resolver Database</a>

The External Resolver can perform a lookup operation for all the package dependencies of a VIN to the Resolver database in the Database Server over TCP on port 3306.

   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform a SELECT operation with the given VIN and if an entry is found, it will respond with all the software dependencies for the given VIN data.
   * If the External Resolver authenticates successfully with the correct Username/Password credentials, upon its request, the Database Server can perform an SELECT operation with the given VIN and if no entry is found, it will respond with a 'Record does not exists' message.
   * If SOTA Server does not authenticate successfully due to incorrect Username/Password credentials against the Database Server, the Database Server should reject the connection.


## <a name="b-7">[B-7](#) SOTA Core - RVI Node Server</a>

### <a name="b7-wl-1">[B7-WL-1](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b7-wl-1) SOTA Core sends Software Update Metadata for VIN to RVI Node Server</a>

Core can send a software update [main Package ID, dependent Package IDs to install, date/time interval, priority, creation date/timestamp] for each VIN to the RVI Node using JSON over HTTP on port 80.

   * Upon Core's request, the RVI Node can schedule the installation of the software packages listed for every given VIN if the task is scheduled without errors, it will respond with the subset of all VINs that passed all filters in the response body and a 200 status code.
   * Upon Core's request, the RVI Node can schedule the installation of the software packages listed for every given VIN and if any errors occur, it will respond with a 'Task scheduling' message in the response body and a 412 status code.

### <a name="b7-wl-2">[B7-WL-2](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b7-wl-2) SOTA Core sends "Software Update Available" notification to RVI Node Server</a>

SOTA Core can send "Software Update Available" notifications [Package ID, Size, Download Index, Description] to RVI Node Server using JSON on port 80 over HTTP.

   * Upon SOTA Core's request, the RVI Node Server can start the software update process and if the update is finished without errors, it will respond with 'Installation of *Package ID* complete' in the response body and a 200 status code.
   * Upon SOTA Core's request, the RVI Node Server can start the software update process and if the update is interrupted due to lost network, it will try to reconnect to RVI Node Server X times to resume the update.

### <a name="b7-wl-3">[B7-WL-3](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b7-wl-3) RVI Node Server sends "Initiate Software Download" notification to SOTA Core</a>

RVI Node Server can send a "Initiate Software Download" [Download Index] notification to SOTA Core using JSON on port 80 over HTTP.

   * Upon the RVI Node Server's request, SOTA Core can start the update download process and if the update is finished without errors, it will respond with 'Installation of *Package ID* complete' in the response body and a 200 status code.
   * Upon the RVI Node Server's request, SOTA Core can start the update download process and if the update is interrupted due to lost network, it will try to reconnect to RVI Node Server to resume the update.
   * Upon the RVI Node Server's "Cancel Software Download" request, SOTA Core can interrupt the update download process.

### <a name="b7-wl-4">[B7-WL-4](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b7-wl-4) SOTA Core sends "Start Download" notification to RVI Node Server</a>

SOTA Core can send a "Start Download" notification to RVI Node Server using JSON on port 80 over HTTP.

   * Upon SOTA Core's request, RVI Node Server can start the download process and if the update is finished without errors, it will respond with 'Installation of *Package ID* complete' in the response body and a 200 status code.
   * Upon the RVI Node Server's request, SOTA Core can start the update download process and if the update is interrupted due to lost network, it will try to reconnect to RVI Node Server to resume the update.
   * Upon the RVI Node Server's "Cancel Software Download" request, SOTA Core can interrupt the update download process.

### <a name="b7-wl-5">[B7-WL-5](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b7-wl-5) SOTA Core sends lowest numbered data block to RVI Node Server</a>

SOTA Core can send the lowest numbered data block to RVI Node Server using JSON on port 80 over HTTP.

   * Upon SOTA Core's request, RVI Node Server can accept the lowest numbered data block and if the data block is received without errors, it will acknowledge of successful data block receipt in the response body and a 200 status code.
   * Upon SOTA Core's request, RVI Node Server can accept the lowest numbered data block and if the data block has been received before the data block will be discarded and the next data block will be requested.
   * Upon SOTA Core's request, RVI Node Server can accept the lowest numbered data block and if the data block is interrupted due to network loss, it will attempt to reconnect X times and transmit again the data block.

### <a name="b7-wl-6">[B7-WL-6](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b7-wl-6) SOTA Core sends "Finalise Download" notification to RVI Node Server</a>

SOTA Core can send a "Finalize Download" notification to RVI Node Server using JSON on port 80 over HTTP.

   * Upon SOTA Core's request, RVI Node Server can confirm the completion of download process and if the download is finished without errors, it will respond with 'Download of *Package ID* complete' in the response body and a 200 status code.
   * Upon SOTA Core's request, RVI Node Server can confirm the completion of download process and if data blocks are missing, it will respond with 'Incomplete Download' in the response body and a 400 status code.
   * Upon the RVI Node Server's request, SOTA Core can start the update download process and if the update is interrupted due to lost network, it will try to reconnect to RVI Node Server to resume the update.

### <a name="b7-wl-7">[B7-WL-7](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b7-wl-7) SOTA Core sends Install Report to RVI Node Client</a>

SOTA Client can send an Install Report to RVI Node Client the  using JSON on port 80 over HTTP.

   * Upon the SOTA Client's request, RVI Node Client can accept the Install Report and if the installation was finished without errors, it will respond with '*Package ID* success' in the response body and a 200 status code.
   * Upon the SOTA Client's request, RVI Node Client can accept the Install Report and if the VIN is already marked as complete, it will respond with '*Package ID* failed' in the response body and a 409 status code.
   * Upon the SOTA Client's request, RVI Node Client can accept the Install Report and if the VIN is already marked as failed, it will respond with '*Package ID* failed' in the response body and a 409 status code.


## <a name="b-8">[B-8](#) RVI Node Server - RVI Node Client</a>

### <a name="b8-wl-1">[B8-WL-1](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b8-wl-1) RVI Node Server sends "Software Update Available" notification to RVI Node Client</a>

RVI Node Server can send "Software Update Available" notifications [Package ID, Size, Download Index, Description] to RVI Node Client.

### <a name="b8-wl-2">[B8-WL-2](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b8-wl-2) RVI Node Server sends "Start Download" notification to RVI Node Client</a>

RVI Node Server can send a "Start Download" notification to RVI Node Client.

### <a name="b8-wl-3">[B8-WL-3](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b8-wl-3) RVI Node Server sends lowest numbered data block to RVI Node Client</a>

RVI Node Server can send the lowest numbered data block to RVI Node Client.

### <a name="b8-wl-4">[B8-WL-4](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b8-wl-4) RVI Node Server sends "Finalise Download" notification to RVI Node Client</a>

RVI Node Server can send a "Finalize Download" notification to RVI Node Client.

### <a name="b8-wl-5">[B8-WL-5](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b8-wl-5) RVI Node Client sends Install Report to RVI Node Server</a>

RVI Node Client can send an Install Report to the RVI Node Server.


## <a name="b-9">[B-9](#) RVI Node Client- SOTA Client</a>

### <a name="b9-wl-1">[B9-WL-1](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b9-wl-1) RVI Node Client sends "Software Update Available" notification to SOTA Client</a>

RVI Node Client can send "Software Update Available" notifications [Package ID, Size, Download Index, Description] to SOTA Client the  using JSON on port 80 over HTTP.

   * Upon the RVI Node Clients's request, the SOTA Client can start the software update process and if the update is finished without errors, it will respond with 'Installation of *Package ID* complete' in the response body and a 200 status code.
   * Upon the RVI Node Client's request, the SOTA Client can start the software update process and if the update is interrupted due to lost network, it will try to reconnect to RVI Node Server X times to resume the update.

### <a name="b9-wl-2">[B9-WL-2](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b9-wl-2) RVI Node Client sends "Initiate Software Download" notification to RVI Node Server</a>

The RVI Node Client can send "Initiate Software Download" notification to RVI Node Server.

### <a name="b9-wl-3">[B9-WL-3](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b9-wl-3) RVI Node Client sends "Start Download" notification to SOTA Client</a>

RVI Node Client can send a "Start Download" notification to SOTA Client using JSON on port 80 over HTTP.

   * Upon RVI Node Client's request, SOTA Client can start the download process and if the update is finished without errors, it will respond with 'Installation of *Package ID* complete' in the response body and a 200 status code.
   * Upon the RVI Node Client's request, SOTA Client can start the update download process and if the update is interrupted due to lost network, it will try to reconnect to RVI Node Server to resume the update.
   * Upon the RVI Node Client's "Cancel Software Download" request, SOTA Client can interrupt the update download process.

### <a name="b9-wl-4">[B9-WL-4](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b9-wl-4) RVI Node Client sends lowest numbered data block to SOTA Client</a>

RVI Node Client can send the lowest numbered data block to SOTA Client using JSON on port 80 over HTTP.

   * Upon RVI Node Client's request, SOTA Client can accept the lowest numbered data block and if the data block is received without errors, it will acknowledge of successful data block receipt in the response body and a 200 status code.
   * Upon RVI Node Client's request, SOTA Client can accept the lowest numbered data block and if the data block has been received before the data block will be discarded and the next data block will be requested.

### <a name="b9-wl-5">[B9-WL-5](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b9-wl-5) RVI Node Client sends "Finalize Download" notification to SOTA Client</a>

RVI Node Client can send a "Finalize Download" notification to SOTA Client using JSON on port 80 over HTTP.

   * Upon RVI Node Client's request, SOTA Client can confirm the completion of download process and if the download is finished without errors, it will respond with 'Download of *Package ID* complete' in the response body and a 200 status code.
   * Upon RVI Node Client's request, SOTA Client can confirm the completion of download process and if data blocks are missing, it will respond with 'Incomplete Download' in the response body and a 400 status code.
   * Upon the RVI Node Client's request, SOTA Client can start the update download process and if the update is interrupted due to lost network, it will try to reconnect to RVI Node Server to resume the update.

### <a name="b9-wl-6">[B9-WL-6](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b9-wl-6) SOTA Client sends Install Report to RVI Node Client</a>

SOTA Client can send an Install Report to RVI Node Client the using JSON on port 80 over HTTP.

   * Upon the SOTA Client's request, RVI Node Client can accept the Install Report and if the installation was finished without errors, it will respond with '*Package ID* success' in the response body and a 200 status code.
   * Upon the SOTA Client's request, RVI Node Client can accept the Install Report and if the VIN is already marked as complete, it will respond with '*Package ID* failed' in the response body and a 409 status code.
   * Upon the SOTA Client's request, RVI Node Client can accept the Install Report and if the VIN is already marked as failed, it will respond with '*Package ID* failed' in the response body and a 409 status code.


## <a name="b-10">[B-10](#) SOTA Client - Software Loading Manager</a>

### <a name="b10-wl-1">[B10-WL-1](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b10-wl-1) SOTA Client sends "Software Update Available" notification to Software Loading Manager</a>

SOTA Client can send "Software Update Available" notifications [Package ID, Size, Download Index, Description] to Software Loading Manager using JSON on port 80 over HTTP.

   * Upon SOTA Clients's request, Software Loading Manager can start the software update process and if the update is finished without errors, it will respond with 'Installation of *Package ID* complete' in the response body and a 200 status code.
   * Upon the SOTA Clients's request, Software Loading Manager can start the software update process and if the update is interrupted due to lost network, it will try to reconnect to RVI Node Server X times to resume the update.

### <a name="b10-wl-2">[B10-WL-2](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b10-wl-2) Software Loading Manager sends "Initiate Software Download" notification to SOTA Client</a>

Software Loading Manager can send a "Initiate Software Download" [Download Index] notification from to SOTA Client using JSON on port 80 over HTTP.

   * Upon the Software Loading Manager's request, SOTA Client can start the update download process and if the update is finished without errors, it will respond with 'Installation of *Package ID* complete' in the response body and a 200 status code.
   * Upon the Software Loading Manager's request, SOTA Client can start the update download process and if the update is interrupted due to lost network, it will try to reconnect to RVI Node Server to resume the update.
   * Upon the Software Loading Manager's "Cancel Software Download" request, SOTA Client can interrupt the update download process.

### <a name="b10-wl-3">[B10-WL-3](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b10-wl-3) SOTA Client sends "Initiate Software Download" notification to RVI Node Client</a>

SOTA Client can accept a "Initiate Software Download" [Download Index] notification to RVI Node Client using JSON on port 80 over HTTP.

   * Upon the SOTA Client's request, RVI Node Client can start the update download process and if the update is finished without errors, it will respond with 'Installation of *Package ID* complete' in the response body and a 200 status code.
   * Upon the SOTA Client's request, RVI Node Client can start the update download process and if the update is interrupted due to lost network, it will try to reconnect to RVI Node Server to resume the update.
   * Upon the SOTA Client's "Cancel Software Download" request, RVI Node Client can interrupt the update download process.

### <a name="b10-wl-4">[B10-WL-4](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b10-wl-4) SOTA Client sends "Start Download" notification to Software Loading Manager</a>

SOTA Client can send a "Start Download" notification to Software Loading Manager using JSON on port 80 over HTTP.

   * Upon SOTA Client's request, Software Loading Manager can start the download process and if the update is finished without errors, it will respond with 'Installation of *Package ID* complete' in the response body and a 200 status code.
   * Upon the SOTA Client's request, Software Loading Manager can start the update download process and if the update is interrupted due to lost network, it will try to reconnect to RVI Node Server to resume the update.
   * Upon the SOTA Client's "Cancel Software Download" request, Software Loading Manager can interrupt the update download process.

### <a name="b10-wl-5">[B10-WL-5](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b10-wl-5) SOTA Client sends lowest numbered data block to Software Loading Manager</a>

SOTA Client can send the lowest numbered data block to Software Loading Manager using JSON on port 80 over HTTP.

   * Upon SOTA Client's request, Software Loading Manager can accept the lowest numbered data block and if the data block is received without errors, it will acknowledge of successful data block receipt in the response body and a 200 status code.
   * Upon SOTA Client's request, Software Loading Manager can accept the lowest numbered data block and if the data block has been received before the data block will be discarded and the next data block will be requested.

### <a name="b10-wl-6">[B10-WL-6](https://github.com/advancedtelematic/sota-server/wiki/Whitelisted-Interactions-2.0#b10-wl-6) Software Loading Manager sends Install Report to SOTA Client</a>

Software Loading Manager can send an Install Report to SOTA Client the using JSON on port 80 over HTTP.

   * Upon the Software Loading Manager's request, SOTA Client can accept the Install Report and if the installation was finished without errors, it will respond with '*Package ID* success' in the response body and a 200 status code.
   * Upon the Software Loading Manager's request, SOTA Client can accept the Install Report and if the VIN is already marked as complete, it will respond with '*Package ID* failed' in the response body and a 409 status code.
   * Upon the Software Loading Manager's request, SOTA Client can accept the Install Report and if the VIN is already marked as failed, it will respond with '*Package ID* failed' in the response body and a 409 status code.
