## <a name="TOC">Table of Contents</a>

1. [SOTA Server Configuration](#server-config)
    - [VIN-ADD](#VIN-ADD) Add a VIN to the system
    - [VIN-DEL](#VIN-DEL) Delete an existing VIN
    - [VIN-SEARCH](#VIN-SEARCH) Search for VINs
    - [VIN-SET-DATA-PLAN](#VIN-SET-DATA-PLAN) Associate Data Plan with VIN
    - [VIN-GET-UPDATE-HISTORY](#VIN-GET-UPDATE-HISTORY) Get installation history for VIN
    - [PACKAGE-ADD](#PACKAGE-ADD) Register a new Package with SOTA Server and External Resolver
    - [PACKAGE-SEARCH](#PACKAGE-SEARCH) Search for a Package
    - [PLAN-ADD](#PLAN-ADD) Register a new Data Plan
    - [PLAN-ADD-BILLING-CYCLE](#PLAN-ADD-BILLING-CYCLE) Associate a Billing Cycle with a Data Plan
    - [PLAN-SEARCH](#PLAN-SEARCH) Find existing Data Plan
    - [PLAN-GET-BILLING-CYCLES](#PLAN-GET-BILLING-CYCLES) Get Billing Cycles for a Data Plan
    - [PLAN-ADD-TRAFFIC](#PLAN-ADD-TRAFFIC) Add Traffic Information to active Billing Cycle for Data Plan associated with VIN

1. [External Resolver Configuration](#resolver-config)
    - [FILTER-ADD](#FILTER-ADD) Add a new Filter
    - [FILTER-SEARCH](#FILTER-SEARCH) Search for a Filter
    - [FILTER-VALIDATE](#FILTER-VALIDATE) Test validity of a Filter Expression
    - [FILTER-DELETE](#FILTER-DELETE) Delete a Filter
    - [FILTER-PACKAGE-ADD](#FILTER-PACKAGE-ADD) Associate a Package with a Filter
    - [FILTER-PACKAGE-DELETE](#FILTER-PACKAGE-DELETE) Remove a Package from a Filter
    - [FILTER-SEARCH-PACKAGE-BY-FILTER](#FILTER-SEARCH-PACKAGE-BY-FILTER) Get list of Packages by Filter
    - [FILTER-SEARCH-FILTER-BY-PACKAGE](#FILTER-SEARCH-FILTER-BY-PACKAGE) Get list of Filters by Package
    - [COMP-ADD](#COMP-ADD) Add a Component
    - [VIN-ADD-COMP](#VIN-ADD-COMP) Associate a Component with a VIN
    - [VIN-ADD-PACKAGE](#VIN-ADD-PACKAGE) Associate a Package with a VIN
    - [VIN-DELETE-PACKAGE](#VIN-DELETE-PACKAGE) Remove a Package from a VIN
    - [COMP-SEARCH](#COMP-SEARCH) Search for a Component
    - [VIN-SEARCH-BY-COMP](#VIN-SEARCH-BY-COMP) Find VINs by Component
    - [COMP-SEARCH-BY-VIN](#COMP-SEARCH-BY-VIN) Find Components associated with a VIN
    - [PACKAGE-ADD-DEPENDENCY](#PACKAGE-ADD-DEPENDENCY) Create Dependency between Packages
    - [PACKAGE-GET-DEPENDENCIES](#PACKAGE-GET-DEPENDENCIES) Get Dependencies for a Package
    - [PACKAGE-DEL-DEPENDENCY](#PACKAGE-DEL-DEPENDENCY) Remove Dependency between Packages
    - [PACKAGE-SEARCH-BY-VIN](#PACKAGE-SEARCH-BY-VIN) Find VINs by Package

1. [Installation Queue Management (SOTA Server)](#queue-management)
    - [QUEUE-REQUEST-ADD](#QUEUE-REQUEST-ADD) Queue a package for installation on VINs matching Filter
    - [QUEUE-REQUEST-CANCEL](#QUEUE-REQUEST-CANCEL) Cancel a previous Installation Request
    - [QUEUE-GET-STATUS](#QUEUE-GET-STATUS) Get status for an Installation Request
    - [QUEUE-GET-COMPLETED-VINS](#QUEUE-GET-COMPLETED-VINS) List VINs for which installation is complete for Installation Request
    - [QUEUE-GET-IN-FLIGHT-VINS](#QUEUE-GET-IN-FLIGHT-VINS) List VINs for which installation is ongoing for Installation Request
    - [QUEUE-GET-FAILED-VINS](#QUEUE-GET-FAILED-VINS) List VINs for which installation failed for Installation Request
    - [QUEUE-GET-NEXT-SOFTWARE-UPDATE](#QUEUE-GET-NEXT-SOFTWARE-UPDATE) Get current or next queued Installation Request for VIN
    - [QUEUE-INITIATE-XMIT](#QUEUE-INITIATE-XMIT) Trigger [DEV-WAKEUP](#DEV-WAKEUP) for sleeping VINs with queued Installation Requests
    - [QUEUE-PURGE](#QUEUE-PURGE) Purge failing or expired Installation Requests from Queue
    - [QUEUE-REQUEST-GET-ALL-PACKAGES](#QUEUE-REQUEST-GET-ALL-PACKAGES) Get list of Packages queued for a VIN

1. [Device Interaction](#device-interaction)
    - [DEV-WAKEUP](#DEV-WAKEUP) Send Wake-up event to VIN, triggering [DEV-CONNECT](#DEV-CONNECT)
    - [DEV-CONNECT](#DEV-CONNECT) Device connects to SOTA Server to process or resume Installation Request
    - [DEV-DISCONNECT](#DEV-DISCONNECT) SOTA Server instructs Device to disconnect
    - [UPDATE-NOTIFICATION](#UPDATE-NOTIFICATION) Send any queued Installation Requests ([QUEUE-GET-NEXT-SOFTWARE-UPDATE](#QUEUE-GET-NEXT-SOFTWARE-UPDATE)) to Device
    - [TRIGGER-TRANSFER-START](#TRIGGER-TRANSFER-START) Software Loading Manager requests download from SOTA Server via SOTA Client
    - [TRANSFER-START](#TRANSFER-START) SOTA Server sends Download metadata to Device
    - [TRANSFER-CHUNK](#TRANSFER-CHUNK) SOTA Server sends next Download chunk to Device
    - [TRANSFER-COMPLETE](#TRANSFER-COMPLETE) SOTA Server sends Finalize Download to Device
    - [INSTALL-SOFTWARE-UPDATE](#INSTALL-SOFTWARE-UPDATE) Device installs all received Packages 
    - [INSTALL-REPORT](#INSTALL-REPORT) Device reports Installation Result to SOTA Server
    - [GET-ALL-PACKAGES](#GET-ALL-PACKAGES) Get list of Packages installed on a VIN (from the Device)

## <a name="server-config">SOTA Server Configuration</a>

### <a name="VIN-ADD">[VIN-ADD](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#VIN-ADD) Add a VIN to the system</a>

   - Actors

       * Web Server
       * SOTA Server
       * Resolver

   - Preconditions

       * VIN does not already exist

   - Steps

       * E1 - An ADD-VIN command is sent from Web Server to SOTA Server
       * E2 - VIN is added to the SOTA Server Database
       * E3 - A success code is sent back to Web Server
       * E4 - An ADD-VIN command is snet to External Resolver from Web Server
       * E5 - VIN is added to External Resolver database
       * E6 - A success code is sent back to Web Server

   - Postconditions

       * VIN is part of the system

   - Exceptions

       * X1 - VIN already exists. Triggered by E2, E5

### <a name="VIN-DEL">[VIN-DEL](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#VIN-DEL) Delete an existing VIN</a>

   - Actors

       * Web Server
       * SOTA Server

   - Preconditions

       * VIN has been installed by [VIN-ADD](#VIN-ADD)

   - Steps

       * E1 - A delete VIN command is sent from Web Server to SOTA Server
       * E2 - All references to Packages being installed on given VIN are removed from SOTA Server Database
       * E3 - The VIN is removed from the SOTA Server Database
       * E4 - Any Data Plan references to the VIN are removed from the SOTA Server Database
       * E5 - A success code is sent back to the Web Server
       * E6 - A DELETE-VIN command is sent from Web Server to Resolver
       * E7 - All references to Components being installed on the given VIN are removed from the Resolver Database
       * E8 - All references to Packages being installed on the given VIN are removed from the Resolver Database
       * E9 - The VIN is removed from the Resolver Database
       * E10 - A success code is sent back to the Web Server

   - Exceptions

       * X1 - VIN does not exist. Triggered by E6

### <a name="VIN-SEARCH">[VIN-SEARCH](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#VIN-SEARCH) Search for VINs</a>

### <a name="VIN-SET-DATA-PLAN">[VIN-SET-DATA-PLAN](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#VIN-SET-DATA-PLAN) Associate Data Plan with VIN</a>

### <a name="VIN-GET-UPDATE-HISTORY">[VIN-GET-UPDATE-HISTORY](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#VIN-GET-UPDATE-HISTORY) Get installation history for VIN</a>

### <a name="PACKAGE-ADD">[PACKAGE-ADD](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#PACKAGE-ADD) Register a new Package with SOTA Server and External Resolver</a>

### <a name="PACKAGE-SEARCH">[PACKAGE-SEARCH](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#PACKAGE-SEARCH) Search for a Package</a>

### <a name="PLAN-ADD">[PLAN-ADD](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#PLAN-ADD) Register a new Data Plan</a>

### <a name="PLAN-ADD-BILLING-CYCLE">[PLAN-ADD-BILLING-CYCLE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#PLAN-ADD-BILLING-CYCLE) Associate a Billing Cycle with a Data Plan</a>

### <a name="PLAN-SEARCH">[PLAN-SEARCH](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#PLAN-SEARCH) Find existing Data Plan</a>

### <a name="PLAN-GET-BILLING-CYCLES">[PLAN-GET-BILLING-CYCLES](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#PLAN-GET-BILLING-CYCLES) Get Billing Cycles for a Data Plan</a>

### <a name="PLAN-ADD-TRAFFIC">[PLAN-ADD-TRAFFIC](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#PLAN-ADD-TRAFFIC) Add Traffic Information to active Billing Cycle for Data Plan associated with VIN</a>

## <a name="resolver-config">External Resolver Configuration</a>

### <a name="FILTER-ADD">[FILTER-ADD](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#FILTER-ADD) Add a new Filter</a>

### <a name="FILTER-SEARCH">[FILTER-SEARCH](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#FILTER-SEARCH) Search for a Filter</a>

### <a name="FILTER-VALIDATE">[FILTER-VALIDATE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#FILTER-VALIDATE) Test validity of a Filter Expression</a>

### <a name="FILTER-DELETE">[FILTER-DELETE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#FILTER-DELETE) Delete a Filter</a>

### <a name="FILTER-PACKAGE-ADD">[FILTER-PACKAGE-ADD](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#FILTER-PACKAGE-ADD) Associate a Package with a Filter</a>

### <a name="FILTER-PACKAGE-DELETE">[FILTER-PACKAGE-DELETE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#FILTER-PACKAGE-DELETE) Remove a Package from a Filter</a>

### <a name="FILTER-SEARCH-PACKAGE-BY-FILTER">[FILTER-SEARCH-PACKAGE-BY-FILTER](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#FILTER-SEARCH-PACKAGE-BY-FILTER) Get list of Packages by Filter</a>

### <a name="FILTER-SEARCH-FILTER-BY-PACKAGE">[FILTER-SEARCH-FILTER-BY-PACKAGE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#FILTER-SEARCH-FILTER-BY-PACKAGE) Get list of Filters by Package</a>

### <a name="COMP-ADD">[COMP-ADD](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#COMP-ADD) Add a Component</a>

### <a name="VIN-ADD-COMP">[VIN-ADD-COMP](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#VIN-ADD-COMP) Associate a Component with a VIN</a>

### <a name="VIN-ADD-PACKAGE">[VIN-ADD-PACKAGE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#VIN-ADD-PACKAGE) Associate a Package with a VIN</a>

### <a name="VIN-DELETE-PACKAGE">[VIN-DELETE-PACKAGE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#VIN-DELETE-PACKAGE) Remove a Package from a VIN</a>

### <a name="COMP-SEARCH">[COMP-SEARCH](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#COMP-SEARCH) Search for a Component</a>

### <a name="VIN-SEARCH-BY-COMP">[VIN-SEARCH-BY-COMP](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#VIN-SEARCH-BY-COMP) Find VINs by Component</a>

### <a name="COMP-SEARCH-BY-VIN">[COMP-SEARCH-BY-VIN](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#COMP-SEARCH-BY-VIN) Find Components associated with a VIN</a>

### <a name="PACKAGE-ADD-DEPENDENCY">[PACKAGE-ADD-DEPENDENCY](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#PACKAGE-ADD-DEPENDENCY) Create Dependency between Packages</a>

### <a name="PACKAGE-GET-DEPENDENCIES">[PACKAGE-GET-DEPENDENCIES](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#PACKAGE-GET-DEPENDENCIES) Get Dependencies for a Package</a>

### <a name="PACKAGE-DEL-DEPENDENCY">[PACKAGE-DEL-DEPENDENCY](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#PACKAGE-DEL-DEPENDENCY) Remove Dependency between Packages</a>

### <a name="PACKAGE-SEARCH-BY-VIN">[PACKAGE-SEARCH-BY-VIN](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#PACKAGE-SEARCH-BY-VIN) Find VINs by Package</a>

## <a name="queue-management">Installation Queue Management (SOTA Server)</a>

### <a name="QUEUE-REQUEST-ADD">[QUEUE-REQUEST-ADD](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#QUEUE-REQUEST-ADD) Queue a package for installation on VINs matching Filter</a>

### <a name="QUEUE-REQUEST-CANCEL">[QUEUE-REQUEST-CANCEL](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#QUEUE-REQUEST-CANCEL) Cancel a previous Installation Request</a>

### <a name="QUEUE-GET-STATUS">[QUEUE-GET-STATUS](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#QUEUE-GET-STATUS) Get status for an Installation Request</a>

### <a name="QUEUE-GET-COMPLETED-VINS">[QUEUE-GET-COMPLETED-VINS](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#QUEUE-GET-COMPLETED-VINS) List VINs for which installation is complete for Installation Request</a>

### <a name="QUEUE-GET-IN-FLIGHT-VINS">[QUEUE-GET-IN-FLIGHT-VINS](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#QUEUE-GET-IN-FLIGHT-VINS) List VINs for which installation is ongoing for Installation Request</a>

### <a name="QUEUE-GET-FAILED-VINS">[QUEUE-GET-FAILED-VINS](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#QUEUE-GET-FAILED-VINS) List VINs for which installation failed for Installation Request</a>

### <a name="QUEUE-GET-NEXT-SOFTWARE-UPDATE">[QUEUE-GET-NEXT-SOFTWARE-UPDATE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#QUEUE-GET-NEXT-SOFTWARE-UPDATE) Get current or next queued Installation Request for VIN</a>

### <a name="DEV-WAKEUP">[DEV-WAKEUP](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#DEV-WAKEUP) for sleeping VINs with queued Installation Requests</a>

### <a name="QUEUE-PURGE">[QUEUE-PURGE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#QUEUE-PURGE) Purge failing or expired Installation Requests from Queue</a>

### <a name="QUEUE-REQUEST-GET-ALL-PACKAGES">[QUEUE-REQUEST-GET-ALL-PACKAGES](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#QUEUE-REQUEST-GET-ALL-PACKAGES) Get list of Packages queued for a VIN</a>


## <a name="device-interaction">Device Interaction</a>

### <a name="DEV-WAKEUP">[DEV-WAKEUP](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#DEV-WAKEUP) Send Wake-up event to VIN, triggering [DEV-CONNECT](#DEV-CONNECT)</a>

### <a name="DEV-CONNECT">[DEV-CONNECT](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#DEV-CONNECT) Device connects to SOTA Server to process or resume Installation Request</a>

### <a name="DEV-DISCONNECT">[DEV-DISCONNECT](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#DEV-DISCONNECT) SOTA Server instructs Device to disconnect</a>

### <a name="QUEUE-GET-NEXT-SOFTWARE-UPDATE">[QUEUE-GET-NEXT-SOFTWARE-UPDATE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#QUEUE-GET-NEXT-SOFTWARE-UPDATE) to Device</a>

### <a name="TRIGGER-TRANSFER-START">[TRIGGER-TRANSFER-START](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#TRIGGER-TRANSFER-START) Software Loading Manager requests download from SOTA Server via SOTA Client</a>

### <a name="TRANSFER-START">[TRANSFER-START](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#TRANSFER-START) SOTA Server sends Download metadata to Device</a>

### <a name="TRANSFER-CHUNK">[TRANSFER-CHUNK](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#TRANSFER-CHUNK) SOTA Server sends next Download chunk to Device</a>

### <a name="TRANSFER-COMPLETE">[TRANSFER-COMPLETE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#TRANSFER-COMPLETE) SOTA Server sends Finalize Download to Device</a>

### <a name="INSTALL-SOFTWARE-UPDATE">[INSTALL-SOFTWARE-UPDATE](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#INSTALL-SOFTWARE-UPDATE) Device installs all received Packages </a>

### <a name="INSTALL-REPORT">[INSTALL-REPORT](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#INSTALL-REPORT) Device reports Installation Result to SOTA Server</a>

### <a name="GET-ALL-PACKAGES">[GET-ALL-PACKAGES](https://github.com/advancedtelematic/sota-server/wiki/Use-Cases#GET-ALL-PACKAGES) Get list of Packages installed on a VIN (from the Device)</a>


