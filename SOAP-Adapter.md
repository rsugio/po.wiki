_N.B. Данные параметры адаптера доступны и корректно работают в зависимости от версии, SP и PL компонент системы. Просьба не ругать авторов, если ваша версия компонент ниже требуемого_

_N.B. Минимальная версия SP указана ниже для каждой версии NetWeaver. Отражён минимальный SP, который содержит указанную функциональность. Функциональность может быть доступна только начиная с определённого PL в рамках указанной или последующих SP. Детали применимости -- см. релевантные ноты_

| Parameter | Default | Description | Direction | NW 7.31 | NW 7.40 | NW 7.50 |
| --- | --- | --- | --- | --- | --- | --- | 
| [XMBWS.SniImplementation](#xmbwssniimplementation) | false | [2985196](https://me.sap.com/notes/2985196) |  Receiver | ※ | ※ | SP015 |
| [XMBWS.NoSOAPIgnoreStatusCode](#note-1055678) | false | [1055678](https://me.sap.com/notes/1055678) |  Receiver | SP000 | SP000 | SP000 |
| value.encoded | false | - |  Receiver | ? | ? | ? |
| Party | false | - |  Receiver | ? | ? | ? |
| Service | false | - |  Receiver | ? | ? | ? |
| [XMBWS.replaceMessageGUID](#notes-2893465-2925704) | false | [2925704](https://me.sap.com/notes/2925704/E) [2893465](https://me.sap.com/notes/2893465/E)  |  Receiver | ? | ? | ? |
| XMBWS.KeepHeaders | false | - |  Receiver | ? | ? | ? |
| [suppressAppFault](#note-2090599) | false | [2090599](https://me.sap.com/notes/2090599/E) |  Receiver | SP009 | SP004 | SP000 |
| [noSOAPMakeSysErrFromResponseFault](#note-1533195) | false | [1533195](https://me.sap.com/notes/1533195/E) |  Receiver | SP003 | SP000 | SP000 |
| [XMBWS.SoapIsNotLastModule](#note-2282940) | false | [2282940](https://me.sap.com/notes/2282940/E) |  Receiver | SP003 | SP000 | SP000 |







# XMBWS.SniImplementation

## Symptom

When SOAP adapter is configured at receiver side in a synchronous scenario to call the services of an external partner via https with Proxy configured. The partner declines the calls with response code 400 due to handshake failure. The calls were rejected because SOAP adapter is not providing the correct FQDN in the SNI TLS server extension. Instead of target host the external partner receives the FQDN of the proxy server configured in SOAP receiver channel, as SNI target.


## Reason and Prerequisites

Special Development.

When SOAP receiver channel is configured in HTTPS mode with Proxy setup.

## Solution

Please configure the parameter ﻿**XMBWS.SniImplementation** with value **true** in module tab under XISOAPAdapterBean to activate the feature. By default the value is **false**.

# Note 1055678

## Symptom

This note corrects a potentially incompatible change introduced in note

  _933599 XI 3.0 soap receiver in nosoap mode ignores HTTP status code_

Prior to note 933599, the nosoap mode of the receiver SOAP adapter ignored the HTTP status code. Note 933599 corrected this behavior by including the HTTP status code check to treat HTTP 4xx/5xx responses as XI System error. Some application, however, had been already developed to depend on the prior behavior of accepting any responses.

In order to provide compatibility with those applications, this note provides a configurable option to disable the HTTP status code check.

## Reason and Prerequisites

Program error

The HTTP status code check for the nosoap mode of the SOAP receiver adapter can be disabled by the following module parameter for the SOAP adapter module

_parameter name: XMBWS.NoSOAPIgnoreStatusCode_
_parameter value: true or false (default is false)_

Setting the above parameter to true will configure the SOAP receiver adapter to ignore the HTTP status code.

## Solution

Apply the following patch according to the SP version

# Notes 2893465 2925704

## Symptom

When PI SOAP adapter with XI protocol is configured in multiple ICOs in the same Adapter then, the processing fails when the message is sent from first ICO to second ICO in Asynchronous mode, with duplicate message-ID.

When PI SOAP adapter with XI protocol is configured in multiple ICOs in the same Adapter then, the processing fails when the message is sent from first ICO to second ICO in Synchronous mode, with duplicate message-ID.

## Reason and Prerequisites

This is a new requirement as it was never implemented in PI SOAP adapter with XI protocol processing.

Configure two ICO scenarios, where SOAP adapter with XI protocol is configured at received side in first ICO and at sender side in second ICO.

## Solution

Code changes have been made at the receiver side processing of SOAP adapter to consider new GUID when such kind of request comes in Asynchronous / Synchronous mode.  For this, you have to configure a module parameter **XMBWS.replaceMessageGUID** with value **true** (both without quotes) under the SOAP adapter module i.e.,  XISOAPAdapterBean.

By default, the value is set to false and SOAP receiver adapter will not process the request between two ICOs inside the same Adapter Engine.

# Notes 2090599 

## Symptom

In the scenario where SOAP Receiver adapter is used and while processing in Synchronous mode, gets an application error as a response. But the response is expected to contain error and do not want the channel monitoring to indicate this as an error and change the channel's monitoring status to RED (from GREEN). Currently there is no way to suppress these errors.

## Reason and Prerequisites

In the current implementation of PI SOAP adapter, this option (to suppress the application fault) is not available.

PI SOAP Receiver adapter, processing messages in Synchronous  mode.

## Solution

Please set the parameter **suppressAppFault** to **true** as a Module Parameter in the SOAP Receiver adapter. If it is set to **true**, then you can suppress the Application fault error in the auditlog and also avoid channel's monitoring status being changed from GREEN to RED.

# Notes 1533195 

## Symptom

Application fault or System fault response messages in synchronous receiver SOAP scenarios, received from the target system, are not transferred to the PI Integration Engine with the expected format after upgrade.

## Reason and Prerequisites


A new behavior has been introduced with SAP Note 1109648 for the cases when the target system of a receiver SOAP adapter in no-SOAP mode has returned a fault message in synchronous business scenarios. As a result, the response message to the Integration Engine comes with newly introduced format. Therefore, mapping programs or other programming flow at the Integration Engine which depend on that, would fail.

The difference in the formats is as follow:

-- The new format after the changes of Note 1109648: the SOAP faults received by the target system are treated as adapter framework internal errors and again treated further as **HTTP 500 Internal Server Error** but in the format:

_<SAP:Error xmlns:SAP="http://sap.com/xi/XI/Message/30"
            xmlns:SOAP="http://schemas.xmlsoap.org/soap/envelope/"
            SOAP:mustUnderstand="1">
  <SAP:Category>XIAdapterFramework</SAP:Category>
  <SAP:Code area="MESSAGE">GENERAL</SAP:Code>
  <SAP:P1 />
  <SAP:P2 />
  <SAP:P3 />
  <SAP:P4 />
  <SAP:AdditionalText>com.sap.aii.af.ra.ms.api.DeliveryException:
     SOAP: response message contains an error
     XIAdapter/HTTP/ADAPTER.HTTP_EXCEPTION -
     HTTP 500 Internal server error</SAP:AdditionalText>
  <SAP:ApplicationFaultMessage namespace="" />
  <SAP:Stack />
  <SAP:Retry>M</SAP:Retry>
</SAP:Error>_

No payload follows to this message as it is treated as unsuccessful in the Adapter Framework.


-- Prior to the changes of Note 1109648: the faults received by the target system are treated further as HTTP 500 Internal Server Error and sent to Integration Engine in the format:

_<SAP:Error xmlns:SAP="http://sap.com/xi/XI/Message/30"
           xmlns:SOAP="http://schemas.xmlsoap.org/soap/envelope/"
            SOAP:mustUnderstand="1">
  <SAP:Category>XIAdapter</SAP:Category>
  <SAP:Code area="HTTP">ADAPTER.HTTP_EXCEPTION</SAP:Code>
  <SAP:P1 />
  <SAP:P2 />
  <SAP:P3 />
  <SAP:P4 />
  <SAP:AdditionalText>
      HTTP 500 Internal server error
  </SAP:AdditionalText>
  <SAP:ApplicationFaultMessage namespace="" />
  <SAP:Stack />
  <SAP:Retry>M</SAP:Retry>
</SAP:Error>_

The payload with the fault XML follows.
The message is successful in the Adapter Framework.

## Solution

The current note resolves the conflict by making it switchable. A new parameter to SOAP adapter's module is introduced:

      **noSOAPMakeSysErrFromResponseFault**

The default value is **true**. This means that the behavior is the one introduced by the the change of Note 1109648, that is the errors have the first format shown above. If you need the format before the changes of Note 1109648, for the default module sap.com/com.sap.aii.af.soapadapter/XISOAPAdapterBean set:

      Module Key  =  soap
  Parameter Name  =  **noSOAPMakeSysErrFromResponseFault**
Parameter Value  =  **false**

In addition, you can set the receiver SOAP adapter to completely ignore the _HTTP 500 Internal Server Errors_ received by the target system. In this case, the messages are successful in the Adapter Engine and sent as successful to the Integration Engine. The payload of the message contains the fault received by the target system. Refer to SAP Note 1055678 for details on setting this.