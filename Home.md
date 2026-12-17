![Logo](https://github.com/phax/phoss-smp/blob/master/docs/logo/phoss-smp-272-100.png)

Welcome to the "phoss SMP" wiki!

**Latest release: 8.8.1 (2026-12-17)** - See [[Migrations]] to read on specific upgrade requirements.

Goto the [[Download]] page to see how and where to grab the latest version.

This is an SMP (Service Metadata Publisher) server to be used in the Peppol eDelivery network and in CEF eDelivery based networks.
An SMP is a decentralized registry and can handle the registration for multiple Access Points (APs).
It is queried upon document exchange for the correct endpoint URL to deliver the document to as well as for the certificate to encrypt the message for the receiver.
The endpoint URL depends on the participant identifier, the document type identifier, the process identifier and the used transport protocol.

phoss SMP supports the following specifications (the differentiation happens in the [[Configuration]] file):
* [Peppol SMP specification 1.x](https://docs.peppol.eu/edelivery/)
* [OASIS BDXR SMP specification 1.0](http://docs.oasis-open.org/bdxr/bdx-smp/v1.0/os/)
    * Including the special case for Croatia (aka HR eDelivery)
* [OASIS BDXR SMP specification 2.0](http://docs.oasis-open.org/bdxr/bdx-smp/v2.0/os/)

Per December 2025, **more than 60% of all Peppol production SMPs run phoss SMP**

For a quick start guide to setup an SMP for Peppol: see the step by step tutorial in https://github.com/phax/phoss-smp/tree/master/docs

Note: this Wiki always refers to the latest SMP server only.  

If you have specific questions or need commercial support, don't hesitate to contact me by email (philip[at]helger.com).

---

This project is neither sponsored nor endorsed by OpenPeppol AISBL.

# Kudos

* Thanks to [Jerry / @jerouris](https://github.com/jerouris) for providing the initial Vagrant configuration
* Thanks to [David / @dhixon](https://github.com/dhixon) for pointing me in the direction of Docker

# Screenshots (from a slightly older version)

Public start page of the SMP:
![SMP public area example](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-public.png)


Overview of all service groups in the management area:
![SMP manage service groups](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-secure-servicegroup-list.png)


Create a new SMP service group:
![SMP create service groups](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-secure-servicegroup-create.png)


Show all endpoints of all service groups in a list:
![SMP endpoint list](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-secure-endpoint-list.png)


or show all endpoints of all service groups in a tree structure:
![SMP endpoint tree](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-secure-endpoint-tree.png)


Create a new endpoint:
![SMP create endpoint](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-secure-endpoint-create.png)


or copy and existing endpoint:
![SMP copy endpoint](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-secure-endpoint-copy.png)


Show tasks and problems:
![SMP tasks and problems](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-secure-tasks-problems.png)


Modify certain settings at runtime:
![SMP settings](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-secure-settings.png)


Manage Peppol Directory Business Cards: 
![Peppol Directory Business Card list](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-secure-bc-list.png)


Edit Peppol Directory Business Cards online: 
![Edit Business Cards](https://raw.githubusercontent.com/wiki/phax/phoss-smp/images/smp-secure-bc-edit.png)
