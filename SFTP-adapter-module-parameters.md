B2B SFTP Adapter 1.0 Add-on

_N.B. Данные параметры адаптера доступны и корректно работают в зависимости от версии, SP и PL компонент системы. Просьба не ругать авторов, если ваша версия компонент ниже требуемого_

_N.B. Минимальная версия SP указана ниже для каждой версии NetWeaver. Отражён минимальный SP, который содержит указанную функциональность. Функциональность может быть доступна только начиная с определённого PL в рамках указанной или последующих SP. Детали применимости -- см. релевантные ноты_

Описанные ниже параметры ведутся через табличную настройку, скрытую за опцией *Advanced Mode*.

| Parameter | Default | Note | Direction | PIB2BSFTP 1.0 |
| --- | --- | --- | --- | --- | 
| [addDefaultFileExtension](#note-2666925) | false | [2666925](https://me.sap.com/notes/2666925/E) | Sender | SP000 |
| [add.default.file.extension](#note-2666925) | false | [2666925](https://me.sap.com/notes/2666925/E) | Sender | SP003 |
| [skipRemoteDirCheck](#skipremotedircheck) | false | [1737547](https://me.sap.com/notes/1737547/E) | Receiver | SP000 |
| [receiveBufferSize](#note-1738500) | 65535 | [1738500](https://me.sap.com/notes/1738500/E) | Sender | SP000 |
| oscomamnd.trace | false | ? | ? | ? |
| [duplicateCheckPersist](#duplicatecheckpersist) | 20160 | [1744700](https://me.sap.com/notes/1744700/E) | Sender | SP000 |
| usePathForLs | false | ? | ? | ? |
| [ignore.error.cd](#note-1859563) | false | [1859563](https://me.sap.com/notes/1859563/E) | Sender/Receiver | SP001 |
| [ignore.error.ls](#note-1859563) | false | [1859563](https://me.sap.com/notes/1859563/E) | Sender/Receiver| SP001 |
| [ignore.error.pwd](#note-1859563) | false | [1859563](https://me.sap.com/notes/1859563/E) | Sender/Receiver | SP001 |
| [file.encoding](#note-1906648) | UTF-8 | [1906648](https://me.sap.com/notes/1906648/E) | Sender/Receiver | SP001 |
| retain.attachment.name | false | ? | ? | ? |
| [connection.mode.permanent](#note-2069078) | false | [2069078](https://me.sap.com/notes/2069078/E) | Receiver | SP003 |
| [auth.method.privatekey](#note-2028233) | false | [2028233](https://me.sap.com/notes/2028233/E) | Sender/Receiver | SP002 |
| [privatekey.view](#note-2028233) | (null) | [2028233](https://me.sap.com/notes/2028233/E) | Sender/Receiver | SP002 |
| [privatekey.entry](#note-2028233) | (null) | [2028233](https://me.sap.com/notes/2028233/E) | Sender/Receiver | SP002 |
| [temp.file.name](#note-2374607) | (null) | [2374607](https://me.sap.com/notes/2374607/E) | Receiver | SP003 |
| [temp.file.msgid](#note-2374607) | false | [2374607](https://me.sap.com/notes/2374607/E) | Receiver | SP003 |
| [temp.file.timestamp](#note-2374607) | false | [2374607](https://me.sap.com/notes/2374607/E) | Receiver | SP003 |
| temp.asma | false | ? | ? | ? |
| skip.path.separator | false | ? | ? | ? |
| skip.directory.check | false | ? | ? | ? |
| bulkrequest.count | 16 | [2228483](https://me.sap.com/notes/2228483/E) [2251462](https://me.sap.com/notes/2251462/E) | Sender | SP000 |
| check.resource.int | false | ? | ? | ? |
| removeProcessedFiles | false | ? | ? | ? |
| [targetFileValidationTimeout](#note-2435101) | 300000 | [2435101](https://me.sap.com/notes/2435101/E) | Receiver | SP004 |
| enableXMLParserSecurity | true | ? | ? | ? |
| [encodingFormat](#note-2544233) | UTF-8 | [2544233](https://me.sap.com/notes/2544233/E) | Sender | SP004 |
| [changeFileEncoding](#note-2544233) | false | --- | Sender | SP004 |
| [enableZlibCompression](#enablezlibcompression) | false | [2638660](https://me.sap.com/notes/2638660/E) | Sender/Receiver | SP004 |
| [customPreferredAuthentication](#note-2655648) | gssapi-with-mic,publickey,keyboard-interactive,password | [2655648](https://me.sap.com/notes/2655648/E) | Sender/Receiver | SP005 |
| enableFCCImprovised | false | ? | ? | ? |
| [encodingScheme](#note-2719363) | UTF-8 | [2719363](https://me.sap.com/notes/2719363/E) | Receiver | SP005 |
| attachmentName.overwrite | false | ? | ? | ? |
| retain.unzip.name | false | ? | ? | ? |
| checkChunkInterrupted | false | ? | ? | ? |
| triggerFileOption | false | ? | ? | ? |
| [maxFilesPerPolling](#note-3091399) | -1 | [3091399](https://me.sap.com/notes/3091399/E) | Sender | SAP_XIAF 7.50 SP023 |
| [archiveXMLContent](#note-3199519) | false | [3199519](https://me.sap.com/notes/3199519/E) | Sender | SP005 + SAP_XIAF 7.50 SP022 |

# Note 2666925
## Symptom
- You are using B2B SFTP Adapter 1.0 Add-on
- You want to set the additional parameter add default file extension to control the extension of archived files
- You are not sure which one to use.

## Resolution
The parameter *addDefaultFileExtension* was delivered in SAP note 1815655 "Default extension added while archiving files on SFTP server" for PIB2BSFTP 1.0 SP000 Patch Level 10, SP001 Patch Level 8 and onwards. When set to *true*, while archiving files on SFTP server, an additional check will be performed to check whether or not the file has **.txt** extension. If not, it will add the extension on the file name. If set to *false*, no check will be done. This feature was delivered to avoid that the file gets archived with an undesired extension.

The parameter *add.default.file.extension* was delivered in SAP note 2104739 "Skip Appending .txt to Archive Filename" for PIB2BSFTP 1.0 SP003 Patch Level 12, SP004 Patch Level 6 and onwards. It should be set as *true*. This feature was delivered for when the archive filename was appended with **.txt** at the end. This was done as a precaution against plausible security breach.

# skipRemoteDirCheck
## Symptom
File Write Operation Always Fails in the SFTP Receiver Channel


## Reason and Prerequisites
Few SFTP Server implementations (example GXS), deviates from RFC and their responses for few operations will differ from the normal SFTP Servers. In few cases, when PI SFTP Adapter issues a request to check existance of a given file, it will reply with postive and the attributes will have a directory flag. PI SFTP Adapter will perform this check before writing the file and it fails due to the unexpected behaviour

## Solution
Advanced moded table is added in both Sender and Receiver channels. If the directory check needs to be removed before writing the file, the parameter *skipRemoteDirCheck* can be configured with any non null value

# Note 1738500
## Symptom
SFTP Adapter is being used in the business scenario for message processing. During message processing,it is noticed that the file retrieve operation fails with the following error: "Inputstream is closed".


## Reason and Prerequisites
For few SFTP Server implementations, the response time for a file get request is slow. Since SAP PI SFTP Adapter uses a higher buffer size as default (i.e. 65535), the get request fails with an error.

## Solution
This issue can solved by using a lesser custom buffer size. The buffer size can be configured by using the advanced mode parameter *receiveBufferSize*. This parameter can be configured by selecting the Advanced Mode option in the Advanced tab of the SFTP channel. A valid value for the above parameter should be entered in the advanced mode table. The legal range of values for the custom buffer size are between 1 to 65535.

# Note 1859563
## Symptom
In certain SFTP servers the following errors are observered: SSH Commands like pwd or cd or ls fail with error.

## Reason and Prerequisites
The error with the pwd/cd/ls commands occur due to incompatibility with certain servers. 

## Solution

It can be solved by using the following advanced parameters in the SFTP channel configuration in the integration directory.

	ignore.error.ls = true
	ignore.error.cd = true
	ignore.error.pwd = true

# Note 2374607
## Symptom
SFTP Adapter is being used in the business scenario for message processing. The option "Use temporary file" is configured in the SFTP receiver channel to create temporary file on the server before writing the original file. During message processing, it has been noticed that the message fails with error *com.sap.engine.interfaces.messaging.api.exception.MessagingException: javax.resource.ResourceException: 4: Moving /dir/filename.xml.tmp to /dir/filename.xml failed*.


## Reason and Prerequisites
Program error.

In the SFTP receiver channel, "Use temporary file" option is being configured under ‘Write modus’  to create a temporary file in the specified target directory which has to be renamed to original target filename later . The temporary file is created by appending system’s date-time along with an extension ‘tmp’ to the filename scheme.  For example, the filename scheme ‘filename.txt’ results in the file name \<system date and time\>filename.txt.tmp. In few scenarios, renaming from temporary file to target file fails with error *Moving /\<dir\>/\<filename>.tmp to /\<dir>/\<filename> failed*.

## Solution
This issue has been resolved by code changes.

Now, if the option "Use temporary file" is selected in the SFTP receiver channel, the temp filename scheme can be configured as per user’s choice. The following advanced mode parameters has been introduced:

- temp.file.name
- temp.file.timestamp
- temp.file.msgid

*temp.file.name* : If the parameter *temp.file.name* is set to some value, then the temporary filename will be created according to the configured filename scheme. The default value for the parameter *temp.file.name* is *tempfile.tmp* which means, if this parameter is configured in the advanced mode table without any value, then the temporary filename will be *tempfile.tmp*.

*temp.file.timestamp*: If the parameter *temp.file.timestamp* is set with value *true* along with the parameter *temp.file.name*, then the tempfile will be created by appending the timestamp to configured filename scheme.

*temp.file.msgid*: If the parameter *temp.file.msgid* is set with value *true* along with the parameter *temp.file.name*, then the tempfile will be created by appending the message id to configured filename scheme.

# duplicateCheckPersist
## Symptom
The duplicate check option is valid for the files which are processed in past 14 days. There is no option to define the custom value


## Reason and Prerequisites
In order to provide the flexibility to define the duplicate check validity, configuration option needs to be provided

## Solution
The *duplicateCheckPersist* parameter can be configured in advanced section of sender channel. The values should be in minutes. For example, 10 days should given as *14400* (10 * 24 * 60). Any incorrect value will fallback to 20160 (14 days).

# Note 2028233
## Symptom
Certain SFTP Server required the users to provide a two factor authentication. The two factor authentication was achieved in the server by sequential request of username/password and public key authenticaiton method or vice versa.

When executing OS commands using %f or %F, users noticed that the replaced values were incorrect.

## Reason and Prerequisites
The two factor authentication method was not supported by the SFTP Adapter.
When the run OS commands are used and the variable substitution values like %f or %F are used, they are incorrectly updated in the runtime. Due to this an unexcepted result is provided in the output/audit logs.

## Solution
Apply the patch provided in the note to solve the the OS commands variable substitution issue.

Two factor authentcation in the SFTP Adapter can be achieved by setting the authentication method to password and then provide the following values in the advanced mode:

- *auth.method.privatekey* - A boolean, which enables two factor authentication
- *privatekey.view* - The view name of the Private key
- *privatekey.entry* - The private key name

# Note 2069078
## Symptom
A new connection is made for every incoming file in SFTP Adapter.

## Reason and Prerequisites
The permanent connection mode was not previously implemented in SFTP adapter

## Solution
Please deploy the latest SFTP adapter patch from service marketplace. Go to Advanced Tab of channel configuration click on Advanced Mode checkbox, in the Additional parameters table put parameter name in the column as *connection.mode.permanent* and put *true* in the corresponding value column.

# enableZlibCompression
## Symptom
When SFTP server uses zlib compression, SFTP adapter will not be able to connect to the server and it throws *JSchException: Algorithm negotiation fail* error.


## Reason and Prerequisites
SFTP adapter uses Jsch library which does not support zlib compression by default. So when SFTP adapter tries to connect to SFTP server which has compression enabled, it fails to connect.

## Solution
A new additional parameter is introduced at both sender and receiver channels: *enableZlibCompression*. The default value of this parameter is *false*. When the parameter's value is *false*, compression will not be enabled. When the parameter value is set to *true*, ZLIB compression will be enabled from the adapter.

# Note 3091399
## Symptom
When there is a large number of files in the source directory, reading all the files in a single polling interval might cause high overhead on the server node.


## Reason and Prerequisites
In the existing design, it is not possible to restrict the maximum number of files to be read per polling cycle.

## Solution
A new additional parameter is introduced at SFTP sender channel: *maxFilesPerPolling*. Default value of the parameter is *-1*. By default, all the files from the source directory are read in a single polling interval. To limit the maximum number of files that should be polled in a single polling interval, set the parameter to a desired positive integer value (1, 2 .. so on).

NOTE: If the value for this parameter is set to *0*, all the files present in the existing directory will be picked up in single polling interval.


# Note 3199519
## Symptom

You are using SFTP sender channel with Message Protocol:File Content Conversion. You have enabled archive mode to archive the file. With some SFTP servers, you are getting error while fetching the original file content (CSV) like 2: cd to \*/ failed. Maybe the directory does not exist. With some SFTP servers, you can get error while parsing like: *ParserException during File content conversioncom.sap.aii.adapter.sftp.ra.rar.conversion.exception.ParserException: Error while reading record: java.io.IOException: error*

## Reason and Prerequisites
Providing option to archive XML or CSV content as per customer's requirement.

## Solution
Code changes have been made to resolve the issue.

A new additional parameter is also introduced at SFTP sender channel: *archiveXMLContent*. Default value of the parameter is *false*. By default, CSV file content will be archived to the mentioned archive directory. Set the value to *true* to archive XML content after content conversion.

# Note 2544233
## Symptom
SFTP Adapter Sender Channel does not support non UTF-8 and special characters like German umlauts, as a result of which the output text is corrupted. This is commonly observed in cases where content conversion is used upon special characters.


## Reason and Prerequisites
The default implementation uses UTF-8 encoding and there is no support for non UTF-8 or other special characters (for encodings like ISO-8859-1).

## Solution
Source level fix to support non UTF-8 and special characters. To enable this feature, the additional parameter encodingFormat has to be set to a specific encoding in the Sender Channel. The default encoding used is UTF-8.

*encodingFormat = ISO-8859-1*

**Дополнение ноты от автора**

Если значение параметра *changeFileEncoding* стоит *false* (значение по-умолчанию), результат CSV->XML перекодировки передаётся в кодировке UTF-8. Если установить значение *true*, то результат передаётся в кодировке, указанной в параметре *encodingFormat*. 

# Note 2435101
## Symptom

Files at the receiver/target side gets overwritten in a cluster node environment in SFTP Adapter. This happens when the file name schema is selected to be in the format \<filename>\_\<timestamp>.\<extension>.


## Reason and Prerequisites
Files get overwritten when the filename schema is in the format \<filename>\_\<timestamp>.\<extension>. This is because multiple application servers process these files independently and there is a chance that 2 server nodes create the file and appends the same timestamp, resulting in a name conflict.

## Solution
Source code change to synchronize between file creation among the multiple server nodes. The SFTP adapter tries to create a new file in case a file with the same name was already created once at the target directory. In case the file creation fails even after the timeout duration, a duplicate file exists error message is thrown.

To override the default timeout value, the additional parameter *targetFileValidationTimeout* (in milliseconds) can be set at the receiver channel (under Advanced Tab).

# Note 2655648
## Symptom
Certain SFTP servers support only a particular type of authentication, while some servers support a few more. In case one of the preferred authentication is not supported from the list of possible authentication mechanism, the logs gets spammed with error messages which results in a false positive error scenario.


## Reason and Prerequisites
With the existing design, the preferred authentication value is set at the JCraft library level and doesn't allow users to configure other preferred authentications.

## Solution
Source code change to allow customer "PreferredAuthentication". Users can make use of the Advanced parameter *customPreferredAuthentication* and set it to the preferred authentication. This parameter can be set at Sender and Receiver channels depending on the requirement.

In case the authentication is not supported, or if there are any type, an Exception received: com.jcraft.jsch.JSchException: Auth fail is observed.

	customPreferredAuthentication = gssapi-with-mic,publickey,keyboard-interactive,password

The above value is the default value provided as part of JCraft library.

Note: Use extreme caution when configuring this parameter and it is alters the default Authentication mechanism.

# Note 2719363 
## Symptom
If the Target accepts the data in encoding other than that supported by the platform's default encoding, the file received is either:

- corrupted or garbled
- not in encoding format as supported by the target


## Reason and Prerequisites
In the current implementation of the PI SFTP Receiver Adapter, platform's default encoding is used for converting the characters to the byte.

*Example*: For Double Byte Characters, if the platform doesn't support double byte characters, the file received is garbled/corrupted. However, If additional VM Parameter *-Dfile.encoding* is UTF-8, the received file is not garbled but is always UTF-8 encoded. Moreover, setting this additional VM Parameter will be applicable for all the file specific interfaces.

## Solution
Code changes have been made in the receiver side processing to support encoding at the channel level for File Content Conversion.

Set the receiver channel advanced mode parameter *encodingScheme* to desired enconding format as supported by the Target SFTP Server and re-start the channel for the changes to reflect.

Default value is UTF-8.

Example: *encodingScheme = MS932* for Japanese Encoding

# Note 1906648 
## Symptom
Support of Umlaut characters with File names

## Reason and Prerequisites
If code pages of operating systems of PI System and SFTP Server points to different encoding, then SFTP adapter may not recognize the file names with Umlaut characters

## Solution
A new parameter *file.encoding* could be added in the advanced mode table section of SFTP Adapter. The required encoding could be assigned to this parameter.

	Eg: file.encoding = ISO-8859-1

Applicable for both Sender and Receiver Side of SFTP Channel Processing.