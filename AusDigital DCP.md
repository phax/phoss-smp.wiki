This page contains some considerations for using phoss SMP with the **AusDigital** *Digital Capability Publisher (DCP)* specification. This is very similar to the PEPPOL and OASIS BDXR SMP specification. The mandatory public REST API is identical to the OASIS BDXR SMP API, whereas the writable API is clearly based on the PEPPOL reference implementation.

Here's how the AusDigital standards are linked with the PEPPOL/OASIS Standards:

<table>
  <thead>
    <tr>
      <td>Component</td>
      <td>AusDigital</td>
      <td>PEPPOL/OASIS</td>
      <td>Notes</td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Central registry</td>
      <td>Digital Capability Locator (DCL)</td>
      <td>Service Metadata Locator (SML)</td>
      <td>*not yet evaluated*</td>
    </tr>
    <tr>
      <td>Decentralized registry</td>
      <td>Digital Capability Publisher (DCP)</td>
      <td>OASIS Service Metadata Publisher 1.0 (SMP)</td>
      <td>
        * Readable APIs are compatible, writable APIs are undefined in OASIS.
        * OASIS SMP data format differs from PEPPOL SMP data format. 
      </td>
    </tr>
    <tr>
      <td>Business Identifiers</td>
      <td>Council policy on the use of business identifiers</td>
      <td>[PEPPOL Policy for the use of identifier](https://joinup.ec.europa.eu/svn/peppol/TransportInfrastructure/PEPPOL_Policy%20for%20use%20of%20identifiers-300.pdf)</td>
      <td>*not yet evaluated*</td>
    </tr>
    <tr>
      <td>Data Format</td>
      <td>Council profile for OASIS UBL 2.1</td>
      <td>Profile of OASIS UBL 2.1</td>
      <td>*not yet evaluated*</td>
    </tr>
  </tbody>
</table>

To use phoss SMP as a DCP consider the following steps:
  * You need at least version 5.0.0 of phoss SMP running on Java 8
  * [[Configuration]]
    * Set the `smp.identifiertype` property to `simple`
    * Set the `smp.rest.type` property to `bdxr`
  * Issues that need clarification
    * Are SML/DCL compatible
    * What about the global truststore
    * Writable API is different

Links:
  * Specification page: http://ausdigital.org/ausdigital-dcp/
  * Specification PDF: https://github.com/ausdigital/ausdigital-dcp/blob/master/docs/1.0/Digital_Capability_Publisher_Implementation_Guide_v1.0.pdf
