_N.B. Данные параметры адаптера доступны и корректно работают в зависимости от версии, SP и PL компонент системы. Просьба не ругать авторов, если ваша версия компонент ниже требуемого_

_N.B. Минимальная версия SP указана ниже для каждой версии NetWeaver. Отражён минимальный SP, который содержит указанную функциональность. Функциональность может быть доступна только начиная с определённого PL в рамках указанной или последующих SP. Детали применимости -- см. релевантные ноты_

| Parameter | Description | Direction | NW 7.40 | NW 7.50 |
| --- | --- | --- | --- | --- | 
| addTopLevelJSONObject | [https://me.sap.com/notes/2598497](https://me.sap.com/notes/2598497) | Sender | ?	| ? |
| useAuthPreemptive | [https://me.sap.com/notes/2918851](https://me.sap.com/notes/2918851) | Receiver | ?	| ? |
| useSAPHttpLibrary | [https://me.sap.com/notes/2981647](https://me.sap.com/notes/2981647) [https://me.sap.com/notes/2483432](https://me.sap.com/notes/2483432) | Sender/Receiver | ?	| ? |
| http2.version | [https://me.sap.com/notes/2981647](https://me.sap.com/notes/2981647) | Sender/Receiver | ?	| ? |
| http.expectContinue | [https://me.sap.com/notes/2981647](https://me.sap.com/notes/2981647) | Sender/Receiver | ?	| ? |
| http.enableExpectContinueOver | [https://me.sap.com/notes/3130858](https://me.sap.com/notes/3130858) | Receiver | ?	| ? |
| traceResponse | [https://me.sap.com/notes/2310654](https://me.sap.com/notes/2310654) | Receiver | ?	| ? |
| EncodeURL | [https://me.sap.com/notes/3355849](https://me.sap.com/notes/3355849) | Sender/Receiver | ?	| ? |
| verifyHostname | --- | Receiver | ?	| ? |
| validateBasicConstraints | [https://me.sap.com/notes/2295870](https://me.sap.com/notes/2295870) | Receiver | ?	| ? |
| minSSLVersion | [https://me.sap.com/notes/2295870](https://me.sap.com/notes/2295870) | Receiver | ?	| ? |
| maxSSLVersion | [https://me.sap.com/notes/2295870](https://me.sap.com/notes/2295870) | Receiver | ?	| ? |
| trustedStore | --- | Receiver | ?	| ? |
| EncodeURLPath | [https://me.sap.com/notes/2966179](https://me.sap.com/notes/2966179) | Receiver | ?	| ? |
| enablePercentEncoding | [https://me.sap.com/notes/3035182](https://me.sap.com/notes/3035182) | Receiver | ?	| ? |
| http.nonProxyHosts | [https://me.sap.com/notes/2580993](https://me.sap.com/notes/2580993) | Receiver | ?	| ? |
| httpChunkStream | [https://me.sap.com/notes/2651567](https://me.sap.com/notes/2651567) | Receiver | ?	| ? |
| Oauth20AutorizationServerRequestType | [https://me.sap.com/notes/2878625](https://me.sap.com/notes/2878625) | Receiver | ?	| ? |
| useJDKSSF | [https://me.sap.com/notes/3365589](https://me.sap.com/notes/3365589) | Receiver | ?	| ? |
| useUTF8CredentialsEncoding | [https://me.sap.com/notes/2620505](https://me.sap.com/notes/2620505) | Receiver | ?	| ? |
| doNotSendDefaultPort | [https://me.sap.com/notes/2897317](https://me.sap.com/notes/2897317) | Receiver | ?	| ? |
| overrideHttpMethod | [https://me.sap.com/notes/2498897](https://me.sap.com/notes/2498897) | Receiver | ?	| ? |
| ProceedRedirects | [https://me.sap.com/notes/2238546](https://me.sap.com/notes/2238546) | Receiver | ?	| ? |
| transferCookieOnRedirect | [https://me.sap.com/notes/2461114](https://me.sap.com/notes/2461114) | Receiver | ?	| ? |
| skipCustomResultConversion | [https://me.sap.com/notes/2768991](https://me.sap.com/notes/2768991) | Receiver | ?	| ? |
| [setAppErrorOnCustomMessage](#setapperroroncustommessage) | [https://me.sap.com/notes/2913362](https://me.sap.com/notes/2913362) | Receiver |  -	| SP13 |
| [faultInterface](#setapperroroncustommessage) | [https://me.sap.com/notes/2913362](https://me.sap.com/notes/2913362) | Receiver | ?	| SP13 |
| [faultInterfaceNS](#setapperroroncustommessage) | [https://me.sap.com/notes/2913362](https://me.sap.com/notes/2913362) | Receiver | ?	| SP13 |
| useResponseErrorMessage | [https://me.sap.com/notes/2223623](https://me.sap.com/notes/2223623) | Receiver | ?	| ? |
| convertToXML11 | [https://me.sap.com/notes/2378808](https://me.sap.com/notes/2378808)  | Sender/Receiver | ?	| ? |
| setIgnoredElements | [https://me.sap.com/notes/2743939](https://me.sap.com/notes/2743939)  | Sender/Receiver | ?	| ? |
| setIgnoreEmptyArrayValues | [https://me.sap.com/notes/2670521](https://me.sap.com/notes/2670521)  | Sender/Receiver | ?	| ? |
| setEscapeForwardSlashAlways | [https://me.sap.com/notes/3266051](https://me.sap.com/notes/3266051) | Sender/Receiver | ?	| ? |
| escapeNonXML10Symbols | [https://me.sap.com/notes/2419064](https://me.sap.com/notes/2419064) | Sender/Receiver | ?	| ? |
| escapeSequence | [https://me.sap.com/notes/2419064](https://me.sap.com/notes/2419064) | Receiver | ?	| ? |
| escapeRestricted | [https://me.sap.com/notes/2419064](https://me.sap.com/notes/2419064) | Sender/Receiver | ?	| ? |
| setRequestXIDynamicHeaders | [https://me.sap.com/notes/2403987](https://me.sap.com/notes/2403987) | Sender/Receiver | ?	| ? |
| includeDTDsInOutput | [https://me.sap.com/notes/3011571](https://me.sap.com/notes/3011571) | Sender/Receiver | ?	| ? |
| usedOAuthHTTPLib | [https://me.sap.com/notes/3102383](https://me.sap.com/notes/3102383) | Receiver | ?	| ? |
| encodeMessageResultValue | [https://me.sap.com/notes/3271437](https://me.sap.com/notes/3271437) | Sender | ?	| ? |
| readXMLWithConfiguredEncoding | [https://me.sap.com/notes/3287133](https://me.sap.com/notes/3287133)  | Sender | ?	| ? |
| addXMLDeclaration | [https://me.sap.com/notes/3063543](https://me.sap.com/notes/3063543) | Sender/Receiver | ?	| ? |
| setStandaloneNo | [https://me.sap.com/notes/3063543](https://me.sap.com/notes/3063543) | Sender/Receiver | ?	| ? |


# setAppErrorOnCustomMessage

## Symptom
You use PI REST receiver channel with configured Custom Error handling and module property *setAppErrorOnCustomMessage* is set to *true*.

You observe that the fault message mapping is not triggered and error is thrown because the normal mapping is executed.

## Reason and Prerequisites
The fault mapping is not executed,  because not all the needed fault interface information is set for the XI ApplicationError response message.

## Solution

When the property *setAppErrorOnCustomMessage* is with value *true*, following two module parameters has been provided for the 'rest' module to define the fault interface information:

- Parameter name: *faultInterface*
- Parameter value: name of the response fault interface for the fault mapping

and

- Parameter name: *faultInterfaceNS*
- Parameter value: response fault interface namespace

