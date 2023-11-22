

| Module | Purpose | NWA 7.50 | B2B Addon | Documentation | Useful articles |
| --- | --- | --- | --- | --- | --- | 
| AF_Modules/AddSOAPHeaderBean | Add custom header fields in SOAPHeader section for SOAP calls | ✔️ | - | ? | [SAP Blog](https://blogs.sap.com/2013/11/22/addsoapheaderbean-module/) |
| AF_Modules/CloneMessageBean | ? | ✔️ | - | ? | ? |
| AF_Modules/DynamicConfigurationBean | ? | ✔️ | - | ? | ? |
| AF_Modules/FormDataBean | ? | ✔️ | - | ? | ? |
| AF_Modules/GetPayloadValueBean | ? | ✔️ | - | ? | ? |
| AF_Modules/MessageLoggerBean | ? | ✔️ | - | ? | ? |
| AF_Modules/MessageTransformBean | ? | ✔️ | - | ? | ? |
| AF_Modules/ModuleSequenceBean | ? | ✔️ | - | ? | ? |
| AF_Modules/MultipartHeaderBean  | ? | ✔️ | - | ? | ? |
| AF_Modules/NotifyResponseBean | ? | ✔️ | - | ? | ? |
| AF_Modules/PayloadSwapBean | ? | ✔️ | - | ? | ? |
| AF_Modules/PayloadWrapperBean | ? | ✔️ | - | ? | ? |
| AF_Modules/PayloadZipBean  | ? | ✔️ | - | ? | ? |
| AF_Modules/PutHeaderValueBean  | ? | ✔️ | - | ? | ? |
| AF_Modules/PutPayloadValueBean  | ? | ✔️ | - | ? | ? |
| AF_Modules/RemovePayloadValueBean | ? | ✔️ | - | ? | ? |
| AF_Modules/RequestOnewayBean  | ? | ✔️ | - | ? | ? |
| AF_Modules/RequestResponseBean  | ? | ✔️ | - | ? | ? |
| AF_Modules/ResponseOnewayBean  | ? | ✔️ | - | ? | ? |
| AF_Modules/SendAckBean | ? | ✔️ | - | ? | ? |
| AF_Modules/SendErrorAckOnFaultBean  | ? | ✔️ | - | ? | ? |
| AF_Modules/StrictXml2PlainBean | ? | ✔️ | - | ? | ? |
| AF_Modules/TextCodepageConversionBean | ? | ✔️ | - | ? | ? |
| AF_Modules/VariableSubstitutionBean | ? | ✔️ | - | ? | ? |
| AF_Modules/WaitResponseBean | ? | ✔️ | - | ? | ? |
| AF_Modules/XIHeaderValidationBean | ? | ✔️ | - | ? | ? |
| AF_Modules/XMLAnonymizerBean | ? | ✔️ | - | ? | ? |
| PGPDecryption | Apply PGP decryption and validation | ✔️ | - | [see below](#PGP) | [see below](#PGP) |
| PGPEncryption | Apply PGP encryption | ✔️ | - | [see below](#PGP) | [see below](#PGP) |
| localejbs/PGPDecryption | Apply PGP decryption and validation | - | ✔️ | [see below](#PGP) | [see below](#PGP) |
| localejbs/PGPEncryption | Apply PGP encryption | - | ✔️ | [see below](#PGP) | [see below](#PGP) |
| SAP_XI_IDOC/IDOCXmlToFlatConvertor | Convert IDOC-XML to IDOC-Flat file | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/74/a45bc07e2043fb9b63295229178903/frameset.htm) | - |
| SAP_XI_IDOC/IDOCFlatToXmlConvertor | Convert IDOC-Flat file to IDOC-XML | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/74/a45bc07e2043fb9b63295229178903/frameset.htm) | - |
| IDocAckBean | Allows XI Message with aleaud.xml file to be processed the same way as ALEAUD IDOC | ✔️ | - | [Note 1811165](#note-1811165) | - |


# PGP

## Documentation

- [PGPDecryption](https://help.sap.com/docs/SAP_PROCESS_INTEGRATION,_SECURE_CONNECTIVITY_ADD-ON/5336c62e683348a8886ff7ef4b15c40f/c662dcc1394d4a798fc4abdb406fa269.html)
- [PGPEncryption](https://help.sap.com/docs/SAP_PROCESS_INTEGRATION,_SECURE_CONNECTIVITY_ADD-ON/5336c62e683348a8886ff7ef4b15c40f/8b11483856d04f6b9c7bf378ecd1670c.html)

## Useful articles

- <https://www.kellton.com/kellton-tech-blog/encryption-decryption-data-pretty-good-privacy-sap-pgp-modules>
- <https://blogs.sap.com/2012/04/10/pgpdecryption-a-simple-how-to-guide/>
- <https://jaehoo.wordpress.com/2022/07/27/sap-pi-po-sftp-to-sftp-scenario-with-pgp-encryption-and-decryption/>


## Module Parameters

| Module | Parameter | Purpose | 
| --- | --- | --- | 
| TBD | TBD | TBD |


# Note 1811165

## Symptom
You are using a sender Java IDoc (IDoc_AAE) communication channel that requires system and/or application acknowledgements.

Some limitations exist for the ALEAUD IDoc handling with XI acknowedgemnets, including:

- No extended information from the ALEAUD IDoc (e.g. text, parameters, etc.) is transmitted to the sender system.
- The correlation between the XI Acknowledgement / ALEAUD IDoc and the original referenced IDoc is based on XI Message ID, instead of IDoc number.

## Reason and Prerequisites
XI Acknowledgements contain header data for the referenced XI message. The correlation is done against XI Message Id. It is not possible to transfer other specific information contained in ALEAUD IDocs as no payload is added to the XI Acknowledgement.

Also if handling received ALEAUD IDocs it is not possible to correlate them to the exact IDoc document - rather than that the correlation happens on XI Message level, thus ALEAUDs are sent for all IDocs in an XI message instead of to the only corresponding IDoc document.

## Solution
An enhanced handling of XI Acknowledgements in the Java IDoc Adapter is introduced:

1. IDoc_AAE sender channel - non IDoc_AAE Receiver channel
- One IDoc received (one IDoc document in one XI message): when acknowledgement is sent by the receiver adapter/system it is uniquely correlated to the IDoc document (as it is the only one in the XI Message) -> ALEAUD is created with a status corresponding to the XI Acknowledgement type and sent to the sender system
- Several IDocs received (n IDoc documents in one XI message): when acknowledgement is sent by the receiver adapter/system it is correlated to each IDoc document in the XI message to which the XI Acknowledgement refers -> multiple ALEAUDs are created with the same status corresponding to the XI Acknowledgement type and they are all sent to the sender system.
2. non IDoc_AAE sender channel - IDoc_AAE receiver channel

As each adapter the IDoc receiver supports system acknowledgements. If required XI Acknowledgements are sent for each IDoc document in the IDoc document list contained in the processed XI message. Additionally, the IDoc receiver adapter adds an "aleaud.xml" payload to the generated XI Acknowledgements that is visible in the message monitoring UIs - it contains information for the concrete IDoc number which it acknowledges. The payload contains a valid IDoc-XML of the ALEAUD (ALEAUD01) with the necessary information to be sent to the sender system. It is up to the sender adapter if this payload will be interpreted or not.

3. IDoc_AAE Sender channel - IDoc_AAE receiver channel
- System XI Acknowledgements sent by the receiver IDoc Adapter: For each IDoc document in the XI Message a separate XI Acknowledgement is sent with an additional "aleaud.xml" payload containing specific ALEAUD IDoc-XML information that is sent to the sender system.
- ALEAUD IDocs sent from the receiver system: Each ALEAUD IDoc document is converted to one or several XI Acknowledgements; for each type - MESTYP - and for each status a separate XI Acknowledgement is created containing a valid ALEAUD IDoc-XML payload (due to the separation each payload contains a 'flat' structure - exactly one E1ADHDR and one E1STATE segments). The sender adapter transmits each XI Acknowledgement with the contained payload to the sender system.


The following conversions between the XI Acknowledgement type and the ALEAUD status code are done during processing:

**Conversion from XI Acknowledgement type to ALEAUD status code:**
- System OK -> 50
- System Error Transient -> 56
- System Error Permanent -> 68
- Application OK -> 53
- Application Error -> 51
- Application not supported -> 50

**Conversion from ALEAUD status code to XI Acknowledgement type:**
- 50 -> System OK
- 52, 53 -> Application OK
- 51 -> Application Error
- other codes -> System Error Transient