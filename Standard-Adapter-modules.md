

| Module | Purpose | NWA 7.50 | B2B Addon | Documentation | Useful articles |
| --- | --- | --- | --- | --- | --- | 
| AF_Modules/AddSOAPHeaderBean | Add custom header fields in SOAPHeader section for SOAP calls | ✔️ | - | ? | [SAP Blog](https://blogs.sap.com/2013/11/22/addsoapheaderbean-module/) |
| AF_Modules/CloneMessageBean | Use CloneMessageBean to replace a currently processed message with a duplicate (clone) message. Use this module together with SendAckBean in your Async-Sync bridge when the sender requests a system acknowledgement. | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/e3/6bc38b786644028ef027fa95ba5da4/content.htm?no_cache=true) | [SAP Blogs](https://community.sap.com/t5/technology-blogs-by-members/bridges-construction-site-3-3-sap-pi-bridges-quot-exotic-quot-and/ba-p/13113635) |
| AF_Modules/DynamicConfigurationBean | You use this module to edit the message header for adapter-specific message attributes. You can add attributes to the header or delete attributes from the header. | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/45/da2239feb22e98e10000000a155369/content.htm?no_cache=true) | ? |
| AF_Modules/FormDataBean | Encapsulate main payload into multipart/form-data envelop | ✔️ | - | [SAP Note 2520753](#Note-2520753) | [SAP Community](https://community.sap.com/t5/technology-blogs-by-members/rest-form-submission-with-dynamic-name-and-filename-attributes/ba-p/13440275) |
| AF_Modules/GetPayloadValueBean | Use GetPayloadValueBean to extract values from the message and store them temporally in the module context. You can use this module in combination with PutPayloadValueBean. | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/d7/d0ee447cfe43d6b44fbe7845781a14/content.htm?no_cache=true) | ? |
| AF_Modules/PutPayloadValueBean  | Use PutPayloadValueBean to enrich the message with values from a module context. You can use this module in combination with GetPayloadValueBean to enrich a response message with information from the request. Normally you use GetPayloadValueBean to extract values from a message, then execute an adapter module (example, synchronous SOAP call) and finally use PutPayloadValueBean to enrich the response with stored values. | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/03/f9286f7b284928b1c41025d4ba1cf4/content.htm?no_cache=true) | ? |
| AF_Modules/RemovePayloadValueBean | Use RemovePayloadValueBean to remove some nodes from the message. You can use this bean in combination with GetPayloadValueBean and PutPayloadValueBean. First you can read some nodes into a module context then you can remove these nodes from the message before sending the message out by an adapter's module. Then you can enrich the response message with previously stored nodes. | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/09/14324ca86f4fa8b0ccbd4e5aaa7139/content.htm?no_cache=true) | ? |
| AF_Modules/MessageLoggerBean | Manual logging of messages in specified step of the process | ✔️ | - | [SAP Note](https://me.sap.com/notes/3011233/E) | [SAP Community](https://community.sap.com/t5/technology-blogs-by-members/message-staging-and-logging-options-in-advanced-adapter-engine-of-pi-po-7/ba-p/12964463) |
| AF_Modules/MessageTransformBean | Apply various message tranformations (XML, flat, CSV, etc) | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/57/0b2c4142aef623e10000000a155106/content.htm?no_cache=true) | [Kellton](https://www.kellton.com/kellton-tech-blog/file-content-conversion-pgp-sap-pi-po) |
| AF_Modules/ModuleSequenceBean | ? | ✔️ | - | ? | ? |
| AF_Modules/MultipartHeaderBean  | You can use this module with the sender mail adapter to add mail attachment attributes, such as content ID, content description, content type, content disposition to dynamic configuration.  | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/fd/66f50ac8d84babaa111c033f411f3d/content.htm?no_cache=true) | [SAP Community](https://community.sap.com/t5/additional-blogs-by-members/pi-xi-quick-tip-preserving-attributes-of-xi-messages-via/ba-p/12907272) |
| AF_Modules/PayloadSwapBean | You use the PayloadSwapBean module to replace the application payload of the XI message that contains the business data with another payload that is appended to the XI message as an additional attachment. | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/2e/bf37423cf7ab04e10000000a1550b0/content.htm?no_cache=true) | ? |
| AF_Modules/PayloadWrapperBean | ? | ✔️ | - | ? | ? |
| AF_Modules/PayloadZipBean  | You use this module to compress one or more payloads or extract payloads from a compressed file. | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/45/da9358a1772e97e10000000a155369/content.htm?no_cache=true) | ? |
| AF_Modules/PutHeaderValueBean  | Use PutHeaderValueBean to modify the message header. In the module configuration you must configure the target header as parameter name and value as parameter value. | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/59/53e670645748869ccaee4b8a0c4f1f/content.htm?no_cache=true) | ? |
| AF_Modules/NotifyResponseBean | You use the NotifyResponseBean module to send a message as a response to an application message. You use the module in a sync/async bridge for sender and receiver channels. | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_ewm900/9.0/en-US/45/202845de34072ce10000000a155369/content.htm?no_cache=true) | [Pitroff](http://sap.pitroff.ru/navodim-mostyi-2-sinhronno-asinhronnyiy-variant/) |
| AF_Modules/WaitResponseBean | The WaitResponseBean module waits for a response message. You use the module in a sync/async bridge for sender and receiver channels. If the response message arrives in the specified time period, it is forwarded. If the response message does not arrive in the specified time period, an exception is set. | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw74/7.4.16/en-US/45/20cd99c2180733e10000000a155369/frameset.htm) | [Pitroff](http://sap.pitroff.ru/navodim-mostyi-2-sinhronno-asinhronnyiy-variant/) |
| AF_Modules/RequestOnewayBean  | sync/async bridge | ✔️ | - | [SAP Help](https://help.sap.com/docs/SAP_NETWEAVER_701/6f32f7136c4b101499aac9e4a5643c40/4520ccefc2180733e10000000a155369.html) | [Pitroff](http://sap.pitroff.ru/navodim-mostyi-2-sinhronno-asinhronnyiy-variant/) |
| AF_Modules/RequestResponseBean  | sync/async bridge | ✔️ | - | [SAP Help](https://help.sap.com/docs/SAP_NETWEAVER_700/129bd0566c531014b4b8e896e5ddc726/4520c210c20a0732e10000000a155369.html) | [Pitroff](http://sap.pitroff.ru/navodim-mostyi-2-sinhronno-asinhronnyiy-variant/) |
| AF_Modules/ResponseOnewayBean  | sync/async bridge | ✔️ | - | [SAP Help](https://help.sap.com/docs/SAP_NETWEAVER_701/6f32f7136c4b101499aac9e4a5643c40/4520cc5dc2180733e10000000a155369.html) | [Pitroff](http://sap.pitroff.ru/navodim-mostyi-2-sinhronno-asinhronnyiy-variant/) |
| AF_Modules/SendAckBean | Use SendAckBean to trigger a system acknowledgement of the requested message. If the sender has requested a system acknowledgement, normally a sender (receiver) adapter channel triggers the ack (acknowledgement). In case of Async-Sync bridge the receiver adapter works in a sync mode. Therefore it cannot trigger a system delivery acknowledgement and this has to be done by the SendAckBean module. Use this module as the very last module in the module chain | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/ac/00eb517dfe41b4a1c62ad88e831686/content.htm?no_cache=true) | ? |
| AF_Modules/SendErrorAckOnFaultBean  | ? | ✔️ | - | ? | ? |
| AF_Modules/StrictXml2PlainBean | ? | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/44/748d595dab6fb5e10000000a155369/content.htm?no_cache=true) | [KEllton](https://www.kellton.com/kellton-tech-blog/file-content-conversion-pgp-sap-pi-po) |
| AF_Modules/TextCodepageConversionBean | Convert charset of main payload | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_nw73ehp1/7.31.19/en-US/45/da2deb47812e98e10000000a155369/content.htm?no_cache=true) | ? |
| AF_Modules/VariableSubstitutionBean | ? | ✔️ | - | ? | ? |
| AF_Modules/XIHeaderValidationBean | Validate header values inside adapter | ✔️ | - | [SAP Help](https://help.sap.com/saphelp_nwpi711/helpdata/en/44/938d702da770d4e10000000a1553f6/content.htm?no_cache=true) | ? |
| AF_Modules/XMLAnonymizerBean | You use this module to anonymize XML elements and attributes by removing namespaces or namespace prefixes from the XML document of the main payload. | ✔️ | - | [SAP Help](https://help.sap.com/doc/saphelp_snc70/7.0/en-US/45/d169186a29570ae10000000a114a6b/content.htm?no_cache=true) | ? |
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


# Note 2520753 
## Symptom

REST adapter require multipart/form-data requests with additional key-value pairs for several scenarios.

## Reason and Prerequisites
The upper adapters construct such requests by serializing the XI message and its attachment to the desired format.

## Solution
With this SAP Note new Adapter Framework modules that allow data attachments to be added to XI message based on fixed or dynamic configurations are introduced.

To use this module, you have to do the following configuration of your channel:

### Module Name
*AF_Modules/FormDataBean*
	
### Module Parameters

The following parameters are used for this module:

	key.<ID>                       - the name for the Content-Disposition attribute
	value.<ID>                    - the data body for the attachment
	location.<ID>                - (optional) you can choose from two predefined values:
 		"fixed" (default value) - it will get the "value.anyValue" parameter value and use it as it is.
 		"headers" - it will get the "value.anyValue" parameter value and use it to match a Dynamic Header.
		The value of the matched Dynamic Header will be used as data body for the attachment.
		The required format for "value.anyValue" is: namespace#headerName

	contentType.<ID>          - (optional) value of Content-Type attribute header
	contentEncoding.<ID>   - (optional) value of Content-Transfer-Encoding attribute header

\<ID\> could be any word or number by your choice.

 

### Usage Example

Module parameters

- key.0 = anyString
- value.0 = AttributeBody
- location.0 = fixed


### Result

	--SAP_xxx_END
	content-disposition: form-data; name="anyString"
	AttributeBody
	--SAP_xxx_END--
