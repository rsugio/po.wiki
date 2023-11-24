_N.B. Данные параметры адаптера доступны и корректно работают в зависимости от версии, SP и PL компонент системы. Просьба не ругать авторов, если ваша версия компонент ниже требуемого_

_N.B. Минимальная версия SP указана ниже для каждой версии NetWeaver. Отражён минимальный SP, который содержит указанную функциональность. Функциональность может быть доступна только начиная с определённого PL в рамках указанной или последующих SP. Детали применимости -- см. релевантные ноты_

Описанные ниже параметры ведутся через табличную настройку, скрытую за опцией *Set Additional Parameters*.

| Parameter | Default | Note | Direction | NW 7.31 | NW 7.40 | NW 7.50 |
| --- | --- | --- | --- | --- | --- | --- | 
| [appendFormParamInPayload](#appendformparaminpayload) | false | [2519625](https://me.sap.com/notes/2519625/E) | Sender | SP022 | SP017	| SP005 |
| LogHostDetail | false | [2295686](https://me.sap.com/notes/2295686/E) | Sender | ? | ?	| ? |
| ChangeContentType | false | [2203472](https://me.sap.com/notes/2203472/E) | Sender | ? | ?	| ? |
| treatNSWithHTTP | false | [1958747](https://me.sap.com/notes/1958747/E) | Sender/Receiver | ? | ?	| ? |
| IgnoreCharset | false | [2172535](https://me.sap.com/notes/2172535/E) | Receiver | ? | ?	| ? |
| logHostDetails | false | [2295686](https://me.sap.com/notes/2295686/E) | Receiver | ? | ?	| ? |
| [preferredContentTypeHeader](#preferredcontenttypeheader) | false | [2284713](https://me.sap.com/notes/2284713/E) | Receiver | SP013 | SP008	| SP001 |
| appendUrlInPayload | false | [1915961](https://me.sap.com/notes/1915961/E) | Receiver | ? | ?	| ? |
| URLEscaping | false | [2112188](https://me.sap.com/notes/2112188/E) | Receiver | ? | ?	| ? |
| [epiLog](#note-2030486) | *\<empty>* | [2030486](https://me.sap.com/notes/2030486/E) | Receiver | SP012 | SP007	| SP000 |
| [proLog](#note-2030486) | *\<empty>* | [2030486](https://me.sap.com/notes/2030486/E) | Receiver | SP012 | SP007	| SP000 |
| treatRespSuccess | false | [1952605](https://me.sap.com/notes/1952605/E) | Receiver | ? | ?	| ? |
| returnContentType | false | [2033044](https://me.sap.com/notes/2033044/E) | Receiver | ? | ?	| ? |
| useIAIKSSL | false | [2609930](https://me.sap.com/notes/2609930/E) | Receiver | ? | ?	| ? |
| httpsProtocols | SSL | [2393811](https://me.sap.com/notes/2393811/E) | Receiver | ? | ?	| ? |
| setAuth | false | [1958104](https://me.sap.com/notes/1958104/E) | Receiver | ? | ?	| ? |
| allowCircularRedirects | false | [2161789](https://me.sap.com/notes/2161789/E) | Receiver | ? | ?	| ? |
| includeNamespace | false | [2508664](https://me.sap.com/notes/2508664/E) | Receiver | ? | ?	| ? |
| DisplayTargetURL | false | [2295686](https://me.sap.com/notes/2295686/E) | Receiver | ? | ?	| ? |
| queryPath | false | [1982331](https://me.sap.com/notes/1982331/E) | Receiver | ? | ?	| ? |
| DynamicURLOption | false | [2296781](https://me.sap.com/notes/2296781/E) | Receiver | ? | ?	| ? |
| [socketTimeout](#note-1806023) | 300000 | [1806023](https://me.sap.com/notes/1806023/E) | Receiver | SP007 | SP002	| SP000 |
| [connectionTimeout](#note-1806023) | 300000 | [1806023](https://me.sap.com/notes/1806023/E) | Receiver | SP007 | SP002	| SP000 |
| [httpReq*XXXX*](#note-1873519) | - | [1873519](https://me.sap.com/notes/1873519/E) | Sender\Receiver | SP008 | SP003	| SP000 |
| [httpResp*XXXX*](#note-1873519) | - | [1873519](https://me.sap.com/notes/1873519/E) | Sender\Receiver | SP008 | SP003	| SP000 |
| [url*XXXX*](#note-1873415) | - | [1873415](https://me.sap.com/notes/1873415/E) | Sender\Receiver | SP008 | SP003	| SP000 |

# Note 1806023
## Symptom
PI HTTP_AAE Adapter is being used in the business scenario for message processing. During processing, it is noticed, that, the HTTP_AAE adapter messages are going into delivering status for long time as the adapter doesn't set any socket timeout on HTTP connection. In case of network issues this could lead to a problem where connection will not be closed for indefinite time and wait until the processing gets completed.

## Reason and Prerequisites
Advance development

## Solution
We introduce two timeout parameters:

1. **connectionTimeout**: Determines the timeout in milliseconds until a connection is established. A timeout value of zero is interpreted as an infinite timeout. This parameter expects a value of type java.lang.Integer. If this parameter is not set, connect operations will time out after 10 secs (i.e., *10000* milliseconds)

2. **socketTimeout**: Defines the socket timeout (SO_TIMEOUT) in milliseconds, which is the timeout for waiting for data. A timeout value of zero is interpreted as an infinite timeout. This parameter expects a value of type java.lang.Integer. If this parameter is not set, read operations will time out after 5mins (i.e., *300000* milliseconds).


# Note 1873519
## Symptom
In the channel configuration of HTTP_AAE Sender/Receiver Adapter, HTTP Request/Response header parameters has been configured. During runtime, the HTTP Header Fields will be checked and XI dynamic header values will be copied into HTTP headers.

As per the current implementation, only 6 Request/Response header parameter can be configured. If more than 6 Request/Response header parameters are required to set, the corresponding values cannot be fetched from the channel configuration.

## Reason and Prerequisites
Advance Development

## Solution
The HTTP_AAE code has been enhanced so that more than 6 Request/Response header parameters can be configured in the HTTP_AAE adapter(Sender/Receiver) channel configuration.

In order to configure more than 6 Request/Response header parameters, *'Additional Parameter*' table should be used. In order to make the channel configurations consistent at sender & receiver, the 'Key' (in the Key/Value pair) should be same both the sides.

Http Request Header and Http Response Header parameters must be configured with a prefix "*httpReq*" and "*httpResp*" respectively.

# Note 1873415
## Symptom
In the channel configuration of HTTP_AAE Sender/Receiver Adapter, HTTP URL parameters has been configured for the Destination. At runtime these HTTP URL parameters are mapped to their respective dynamic headers in the corresponding URL parameter fields.

As per the current implementation, only 6 URL parameter can be configured. If more than 6 URL parameters are required to set in the URL (i.e. in the path), the corresponding values cannot be fetched from the channel configuration.

## Reason and Prerequisites
Advanced Development

## Solution
Now the HTTP_AAE code has been enhanced so that more than 6 URL parameters can be configured in the HTTP_AAE adapter(Sender/Receiver) channel configuration.

In order to configure more than 6 URL parameters, '*Additional Parameter*' table should be used. In order to make the channel configurations consistent at sender & receiver, the 'Key' (in the Key/Value pair) should be same both the sides. URL parameters must be configured with a prefix "*url*".

# preferredContentTypeHeader
## Symptom
PI HTTP_AAE receiver Adapter is being used in the business scenario for message processing. During processing, it is noticed, that, the HTTP_AAE adapter messages are failing with improper HTTP header value format of Content-Type. This is because of RFC-7230 specification.

Currently, the HTTP header of Content-Type looks like,

	Content-Type: multipart/form-data;
      	boundary="----=_Part_6_706482103.1456227961952"

Recommended HTTP header of Content-Type,

	Content-Type: multipart/form-data;boundary="----=_Part_6_706482103.1456227961952"

## Reason and Prerequisites
Advance Development.

As per the RFC-7230 specification, the HTTP header field value shouldn't be extended in multiple lines by preceding each extra line with atleast one space or horizontal tab (obs-fold).  A sender MUST NOT generate a message that includes line folding (i.e., that has any field-value that contains a match to the obs-fold rule) unless the message is intended for packaging within the message/http media type.

For more details, please refer the link: <https://www.rfc-editor.org/rfc/rfc7230.txt>.

## Solution
We introduced a parameter *preferredContentTypeHeader*. Please set the parameter with value *true* to activate the format of the HTTP header, Content-Type.

# appendFormParamInPayload
## Symptom
HTTP_AAE Adapter is being used at sender side in the business scenario for message processing. In the channel configuration when "Set Form" is checked, then there only one "Form Parameter" can be configured.

## Reason and Prerequisites
Bug Fix.

In Plain HTTP Adapter, there is a feature to configure multiple form parameter in the channel configuration for sender HTTP adapter, and the value of this parameter can be sent as the query string, and the same gets copied into the final payload. Currently this feature is only available in Plain HTTP adapter(ABAP) but not implemented in Java HTTP Adapter(HTTP_AAE).

Under the "General Tab" "Set Form" should be checked and the "Main Payload Parameter Name" should be configured in the textbox at the sender side configuration of HTTP_AAE adapter.
Under the "Advanced Tab" set an additional parameter *appendFormParamInPayload* and set it to true.

## Solution
In order to activate this feature, please add the parameter *appendFormParamInPayload* and set it to value *true* in the additional parameter table at sender side HTTP_AAE adapter configuration. Default value of this parameter is set to *false* to prevent the existing functionalities.

Multiple form parameters can be configured at the sender side configuration. Each and every parameter should be seperated by semicolon (;), for example: *md1;md2;md3;md4....* and so on.

# Note 2030486
## Symptom
When Java HTTP adapter (HTTP_AAE) is used to process HTTP requests at receiver side, currently there is no option to configure for 'Prolog' and 'Epilog'. This feature is available in plain HTTP adapter (ABAP). So when you are migrating from PI 7.11 to PI 7.31 then you will be missing this feature.

## Reason and Prerequisites
Advance Development

PI 7.31 HTTP_AAE adapter has to be configured at receiver side.

## Solution

Now the HTTP_AAE code has been enhanced so that you can configure both 'Prolog' and 'Epilog' in the channel configuration of HTTP_AAE receiver adapter.

In additional parameter table, please configure the below parameters:

- *proLog*
- *epiLog*

Both are case-sensitive. And by default their values are *\<empty>*.