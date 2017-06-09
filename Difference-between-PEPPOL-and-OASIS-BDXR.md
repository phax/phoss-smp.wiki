# Source specifications

* OpenPEPPOL SMP specification
  * https://joinup.ec.europa.eu/svn/peppol/PEPPOL_EIA/1-ICT_Architecture/1-ICT-Transport_Infrastructure/13-ICT-Models/ICT-Transport-SMP_Service_Specification-110.pdf

* OASIS BDXR SMP specification
  * http://docs.oasis-open.org/bdxr/bdx-smp/v1.0/cos01/bdx-smp-v1.0-cos01.pdf
  
# Major differences
This section lists the major differences between the OpenPEPPOL SMP specification and the OASIS BDXR specification.

* Namespace URI
* Extension handling
* Data type of endpoint URI
* Changed cardinalities

## Namespace URI

The **PEPPOPL** SMP specification uses 2 different (self-defined) namespaces in their structures:
* http://busdox.org/serviceMetadata/publishing/1.0/
* http://busdox.org/transport/identifiers/1.0/

Additionally WS Addressing and XMLDSig namespaces can be used.

The **OASIS BDXR** SMP specification uses the following namespace in their structures:
* http://docs.oasis-open.org/bdxr/ns/SMP/2016/05

Additionally the XMLDSig namespace can be used.

## Extensions

The **PEPPOL** SMP specification allows for 0-1 extensions per ServiceGroup where each extension could only be an XML element.

The **OASIS BDXR** SMP specification allows for 0-n extensions per ServiceGroup and offers a more sophisticated data model so that extensions can be typed. 

## Data type of Endpoint URI

In the original **PEPPOL** SMP specification the element containing the endpoint URL is defines as follows:
`{http://www.w3.org/2005/08/addressing}EndpointReference`

This references a complex data type from the Web Services Addressing 1.0 specification and was technically difficult to handle.

The **OASIS BDXR** SMP specification changed this to a simple element called `ElementURI` with data type `xs:anyURI`.

## Cardinality changes

The following cardinalities were changed:

* `Endpoint/RequireBusinessLevelSignature`
  * PEPPOL: mandatory, no default value
  * OASIS: optional, default value `false`
* `Endpoint/@transportProfile`
  * PEPPOL: optional (I think by accident)
  * OASIS: mandatory

