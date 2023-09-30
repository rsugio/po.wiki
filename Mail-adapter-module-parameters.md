_N.B. Данные параметры адаптера доступны и корректно работают в зависимости от версии, SP и PL компонент системы. Просьба не ругать авторов, если ваша версия компонент ниже требуемого_

_N.B. Минимальная версия SP указана ниже для каждой версии NetWeaver. Отражён минимальный SP, который содержит указанную функциональность. Функциональность может быть доступна только начиная с определённого PL в рамках указанной или последующих SP. Детали применимости -- см. релевантные ноты_

Описанные ниже параметры ведутся через табличную настройку, скрытую за опцией *Advanced Mode*.

| Parameter | Default | Note | Direction | NW 7.31 | NW 7.40 | NW 7.50 |
| --- | --- | --- | --- | --- | --- | --- | 
| IMail.EnableDuplicateHandling | false | ? | ? | ? | ?	| ? |
| IMail.DisableChannelOnDuplicate | false | ? | ? | ? | ?	| ? |
| IMail.DefaultDuplicateThreshold | -1 | ? | ? | ? | ?	| ? |
| Mail.MailSubject | (null) | ? | ? | ? | ?	| ? |
| Mail.MailFrom | (null) | ? | ? | ? | ?	| ? |
| Mail.MailTo | (null) | ? | ? | ? | ?	| ? |
| Mail.MailCc | (null) | ? | ? | ? | ?	| ? |
| Mail.MailBcc | (null) | ? | ? | ? | ?	| ? |
| Mail.UseMailPackage | false | ? | ? | ? | ?	| ? |
| Mail.KeepAttachments | false | ? | ? | ? | ?	| ? |
| Mail.ForceMultipart | false | ? | ? | ? | ?	| ? |
| isMessageSecurity | false | ? | ? | ? | ?	| ? |
| noScheduler | false | ? | ? | ? | ?	| ? |
| [Mail.MultupartAttachment](#note-2325512) | false | [2325512](https://me.sap.com/notes/2325512/E)  | Sender | SP020 | SP015	| SP007 |
| Mail.Log | 0 | ? | ? | ? | ?	| ? |
| dcTransport | false | ? | ? | ? | ?	| ? |
| IMail.FetchLimit | 2147483647 | ? | ? | ? | ?	| ? |
| IMail.TargetURL | (null) | Sender | ? | ? | ?	| ? |
| IMail.User | (null) | Sender | ? | ? | ?	| ? |
| IMail.Password | (null) | Sender | ? | ? | ?	| ? |
| IMail.Authentication | (null) | Sender | ? | ? | ?	| ? |
| IMail.OAuthentication | false | Sender | ? | ? | ?	| ? |
| IMail.ClientId | (null) | Sender | ? | ? | ?	| ? |
| IMail.TenantId | (null) | Sender | ? | ? | ?	| ? |
| IMail.ClientSecret | (null) | Sender | ? | ? | ?	| ? |
| IMail.OAuthUser | (null) | Sender | ? | ? | ?	| ? |
| Mail.ProxyHost | (null) | Sender/Receiver | ? | ? | ?	| ? |
| Mail.ProxyPort | (null) | Sender/Receiver | ? | ? | ?	| ? |
| Mail.ProxyUser | (null) | Sender/Receiver | ? | ? | ?	| ? |
| Mail.ProxyPassword | (null) | Sender/Receiver | ? | ? | ?	| ? |
| Mail.ContentEncoding | (null)  | Sender | ? | ? | ?	| ? |
| Mail.ContentEncoding | base64  | Receiver | ? | ? | ?	| ? |
| enableDynConfigSender | false | Sender | ? | ? | ?	| ? |
| dc.nameLength | -1 | Sender | ? | ? | ?	| ? |
| dc.multipleEntries | false | Sender | ? | ? | ?	| ? |
| XI.QueueName | (null) | Sender/Receiver | ? | ? | ?	| ? |
| IMail.CheckInterval | 5 | Sender | ? | ? | ?	| ? |
| IMail.CheckIntervalUnit | 60000 | Sender | ? | ? | ?	| ? |
| IMail.DeleteMessages | false | Sender | ? | ? | ?	| ? |
| IMail.DeletedFolder | (null) | Sender | ? | ? | ?	| ? |
| IMail.ResponseFolder | (null) | Sender | ? | ? | ?	| ? |
| IMail.ReturnReport | false | Sender | ? | ? | ?	| ? |
| IMail.AssumeXMLContent | false | Sender | ? | ? | ?	| ? |
| IMail.DuplicateMessageIdDetection | default | Sender | ? | ? | ?	| ? |
| IMail.PersistDuration | 30 | Sender | ? | ? | ?	| ? |
| IMail.RetryAttempts | 3 | Sender | ? | ? | ?	| ? |
| IMail.ErrorFolder | 3 | Sender | ? | ? | ?	| ? |
| IMail.DeleteErrorMails | false | Sender | ? | ? | ?	| ? |
| IMail.displayMessageId | false | Sender | ? | ? | ?	| ? |
| XI.SetContentTransferEncoding | (null) | Sender | ? | ? | ?	| ? |
| XI.ProcessInlineImageAsAttachment | false | Sender | ? | ? | ?	| ? |
| [IMail.refreshToken](#note-3169585) | (null) | Sender | [3169585](https://me.sap.com/notes/3169585/E) | ※ | ※	| SP020 |
| XI.XMLEncoding | (null) | Sender | ? | ? | ?	| ? |
| XI.TransferEncoding | (null) | Sender | ? | ? | ?	| ? |
| XI.Encoding | (null) | Sender | ? | ? | ?	| ? |
| XI.AcceptEncoding | (null) | Sender | ? | ? | ?	| ? |
| XI.SOAPVersion | 1 | Sender/Receiver | ? | ? | ?	| ? |
| XI.SendMode | mpxi | Sender | ? | ? | ?	| ? |
| XI.ProxyHost | (null) | Sender | ? | ? | ?	| ? |
| XI.ProxyPort | (null) | Sender | ? | ? | ?	| ? |
| XI.ProxyUser | (null) | Sender | ? | ? | ?	| ? |
| XI.ProxyPassword | (null) | Sender | ? | ? | ?	| ? |
| XI.TargetURL | (null) | Sender | ? | ? | ?	| ? |
| XI.User | (null) | Sender | ? | ? | ?	| ? |
| XI.Password | (null) | Sender | ? | ? | ?	| ? |
| XI.Client | (null) | Sender | ? | ? | ?	| ? |
| XI.Language | (null) | Sender | ? | ? | ?	| ? |
| OMail.TargetURL | (null) | Receiver | ? | ? | ?	| ? |
| OMail.User | (null) | Receiver | ? | ? | ?	| ? |
| OMail.Password | (null) | Receiver | ? | ? | ?	| ? |
| OMail.Authentication | (null) | Receiver | ? | ? | ?	| ? |
| sendDSN | false | Receiver | ? | ? | ?	| ? |
| OMail.AddContentDisposition | true | Receiver | ? | ? | ?	| ? |
| MIME.AddVersion | true | Receiver | ? | ? | ?	| ? |
| enableDynConfigReceiver| false | Receiver | ? | ? | ?	| ? |
| OMail.ClientId | (null) | Receiver | ? | ? | ?	| ? |
| OMail.TenantId | (null) | Receiver | ? | ? | ?	| ? |
| OMail.ClientSecret | (null) | Receiver | ? | ? | ?	| ? |
| OMail.OAuthUser | (null) | Receiver | ? | ? | ?	| ? |
| OMail.ProxyHost | (null) | Receiver | ? | ? | ?	| ? |
| OMail.ProxyPort | (null) | Receiver | ? | ? | ?	| ? |
| OMail.ProxyUser | (null) | Receiver | ? | ? | ?	| ? |
| useProxy | (null) | Receiver | ? | ? | ?	| ? |
| useProxyAuth| false | Receiver | ? | ? | ?	| ? |


# Note 2325512
## Symptom
You use SOAP or Mail Sender channel and receive messages with multiple embedded attachments. In the Message Monitor it is visualized as only one attachment. When you try to open it the content is scrambled and not understandable.

## Reason and Prerequisites
You need to receive mails and SOAP requests that contain embedded pictures or attachments and PI to visualize them as separate attachments and not like one mixed attachment.

The reason for the previous behavior was a missing functionality in SAP PI to parse and process embedded multipart MIME types. This functionality is provided with the current note.

## Solution
In order to enable that functionality you need to follow the below steps:

1. Apply the patch provided in the Support Packages & Patches section of this SAP Note.

2. Mail Adapter – Go to Communication Channel Configuration of the Mail Sender channel / Parameters / Advanced tab, enable Advanced Mode and add the parameter *Mail.MultupartAttachment = true*
3. SOAP Adapter – Go to NetWeaver Administrator, navigate to Java System Properties / Applications, select com.sap.aii.adapter.soap.app and add the property *processMultipartAttachments = true*

# Note 3169585
##  Symptom
In case of multi server environment, the OAuth tokens stored in the Cache are not retrieved properly. This leads to failure of the scenario during the runtime (error being: Refresh token has to be generated again).

##  Reason and Prerequisites
The Mail sender adapter should be configured to use OAuth token in the multi server environment.

##  Solution
The issue is fixed through code changes. Please apply the patch as present in this note. Addionally a new "Additional Parameter" (as shown in the attached screenshot) is added for the mail sender channel with the name as _IMail.refreshToken_ and the value of refresh token should be stored with this parameter in the mail sender channel (make sure to add the value of token in double quotes, for eg: if the value of refresh token as displayed on browser is 0.ALSKDHLAKSYOQEW.....alsdll, then in channel add following value "0.ALSKDHLAKSYOQEW.....alsdll").
