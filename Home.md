# Unix Test Lab Guides

### **Purpose:** 
Add security services to the Unix Test Lab Guide (TLG) Project

[https://github.com/ethanallis/UTLGCapstone](https://github.com/ethanallis/UTLGCapstone)

Many people want to learn Linux and other BSD based systems but the documentation can be quite confusing.  Also, documentation is often one-off where how to set up an Apache server in one tutorial uses one domain and network addressing scheme and yet another in a different tutorial.  The Unix Test Lab Guides helps to teach Linux and BSDs in context to creating a small network so the domain, naming conventions for hosts, and IP addressing schemes are related to make it easier to understand how everything works together.

### **Deliverables:**
1. Install one of the Base Test Lab Guides.  If you find errors or any omissions please keep a log of those and then create an “Issue” in GitHub for the authors of the document to fix.  Please send the changes in one Issue and ensure it is written professionally and respectfully.

2. Documentation following a specific document template.  (That makes it easy to update and allow others to contribute and follow a template for consistency.)
Follow this format because all guides must be consistent.  https://github.com/ethanallis/UTLGCapstone/blob/main/RockyLinux8/Security%20Services/ModSecurity.adoc

     This text is the same:

     Introduction
     This document is designed to be used in tandem with the Unix Test Lab Guide (TLG) for Rocky Linux 8. It contains instructions on how to install, 
     configure, and test the popular web application security and logging tool: ModSecurity. It will also contain instructions on how to install and 
     configure Nginx, which is highly integrated with ModSecurity. This guide will provide the user a step-by-step guide, upon completion of which will 
     allow them to build thier skills for use in future labs or activities. All configuration steps should be done on the Application Server system 
     unless otherwise noted.

     on all documents, with the exception of the OS to install the services on the version of the OS used.
     Ensure each document has link to the respective product/service’s website, and the email and/or forum for support.

3. The main document is in Asciidoc format so the guides can quickly be converted to PDF and HTML.
4. Editing is performed to minimize typos.
5. **One (1) completed security documentation project is required every week for the respective OS.**

      a. Services/Solutions needed:

           i. Setup GRR and select 3 client features and 3 server features to demonstrate.

           ii. Setup and perform scans with Archer.

           iii. Configure and setup DNS RPZ on your DNS server:
