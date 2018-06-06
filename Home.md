NOMS Project
============

| New
| Operations
| Management
| Stack


A fundamental principle of technical operations is that provisioning is one part of a life cycle in managing services that covers only a part of the operational life of a service. Some of the opinions that influence the NOMS philosophy:

* Services need to be maintained (updated, pruned, patched), not just provisioned
* Services need to be monitored
* Management components around a service should be subject to the same kind of development life cycle as applications themselves
* Operational components which are responsible for a function should be consulted with regard to that function, e.g.:

  * Monitoring should be what you consult to see if something is "working"
  * A configuration should be what you consult for configuration information (such as context)

* Monitoring-driven deployment is desirable for the same reasons as Testing/Behavior-driven development
* NOMS components should have well-defined interfaces and be useful on their own

NOMS is a project and collection of components to address ways to ease building technical infrastructure.

NOMS Components
---------------

* CMDB-API (https://github.com/noms-ops/cmdb-api) - ReST-like CMDB for servers, services, and logical and physical components
* CMDB-UI (https://github.com/noms-ops/cmdb-ui) - Web-based GUI for the NOMS CMDB 
* NagUI (https://github.com/noms-ops/NagUI) - Web-based GUI for Nagios servers
* NCC-API (https://github.com/noms-ops/ncc-api) - ReST-like abstract network API for compute cloud resource management
* noms-client (https://github.com/noms-ops/noms-client) - Ruby CLI and client libraries for NOMS components
* optconfig (https://github.com/noms-ops/optconfig) - Ruby, Bash, Perl and Python library for parsing command-line options and standardized configuration files
* nagcheck (https://github.com/noms-ops/nagcheck) - ReST-ish CGI for executing Nagios service checks
* puppetpublisher (not released) - Wraps r10k to push-synchronize puppetmasters
* factloader (https://github.com/noms-ops/factloader) - Integration utility to load Puppet facts into NOMS CMDB
* noms-puppet (not released) - External node classifier, and utilities and modules to integrate NOMS with Puppet
