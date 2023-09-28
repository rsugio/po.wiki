_N.B. Данные параметры адаптера доступны и корректно работают в зависимости от версии, SP и PL компонент системы. Просьба не ругать авторов, если ваша версия компонент ниже требуемого_

_N.B. Минимальная версия SP указана ниже для каждой версии NetWeaver. Отражён минимальный SP, который содержит указанную функциональность. Функциональность может быть доступна только начиная с определённого PL в рамках указанной или последующих SP. Детали применимости -- см. релевантные ноты_

Описанные ниже параметры ведутся через табличную настройку, скрытую за опцией *Advanced Mode*.

| Parameter | Default | Note | Direction | NW 7.31 | NW 7.40 | NW 7.50 |
| --- | --- | --- | --- | --- | --- | --- | 
| messageLog | false | ? | Sender/Receiver | ? | ?	| ? |
| file.storeResponse / storeResponse | false | ? | Sender | ? | ?	| ? |
| chunkMode | false | ? | Sender | ? | ?	| ? |
| chunkSizeKB | 10 | ? | Sender | ? | ?	| ? |
| contentType | application/xml | ? | Sender | ? | ?	| ? |
| archiveOnException | IGNORE | ? | Sender | ? | ?	| ? |
| continueOnConversionError | false | ? | Sender | ? | ?	| ? |
| ftp.forceNLST | false | ? | Sender | ? | ?	| ? |
| ftp.forceUTF8 | false | ? | Sender/Receiver | ? | ?	| ? |
| initialWait | 30000 | ? | Sender | ? | ?	| ? |
| lockWait | 2000 | ? | Sender | ? | ?	| ? |
| testSleep | 0 | ? | Sender | ? | ?	| ? |
| taskTimeout | -1 | ? | Sender | ? | ?	| ? |
| unlockDelay | -2 | ? | Sender | ? | ?	| ? |
| varSubstitution | false | ? | Sender | ? | ?	| ? |
| varSubstitutionSecurity | true | ? | Sender | ? | ?	| ? |
| useCanonicalPath | false | ? | Sender | ? | ?	| ? |
| ftp.site.sender | (null) | ? | Sender | ? | ?	| ? |
| clusterSyncMode | *(see note)* | ? | Sender | ? | ?	| ? |
| delArchWhenFailed | false | ? | Sender | ? | ?	| ? |
| strictHostnameChecking | true | ? | Sender/Receiver | ? | ?	| ? |
| ignoreFileModificationError | false | ? | Sender | ? | ?	| ? |
| nullCauseModException | false | ? | Sender | ? | ?	| ? |
| nonBlockMode | false | ? | Sender | ? | ?	| ? |
| triggerFileOption | false | ? | Sender | ? | ?	| ? |
| timestampPrecisionSec | false | ? | Sender | ? | ?	| ? |
| timestampPosition | offline | ? | Sender | ? | ?	| ? |
| processACLFile | false | ? | Sender | ? | ?	| ? |
| ftpDirList | ignoreSubDirectory | ? | Sender | ? | ?	| ? |
| ignoreFileNameCaseSensitivity | false | ? | Sender | ? | ?	| ? |
| checkMaxFileSizeWithChunk | false | ? | Sender | ? | ?	| ? |
| retainAdditionalFileName | false | ? | Sender | ? | ?	| ? |
| retainFileName | false | ? | Sender | ? | ?	| ? |
| maxNoFilesPerPolling | -1 | ? | Sender | ? | ?	| ? |
| ftp.timeout | *(see note)* | | Sender/Receiver | ? | ?	| ? |
| ftp.ignoreChangeDirectory | false | ? | Sender/Receiver | ? | ?	| ? |
| ftp.ignoreSourceFileDeletion | false | ? | Sender/Receiver | ? | ?	| ? |
| oscomamnd.trace | false | ? | Sender/Receiver | ? | ?	| ? |
| FixedStructure | false | ? | Sender/Receiver | ? | ?	| ? |
| storeAttachments | false | ? | Receiver | ? | ?	| ? |
| overwriteMode | *(see note)* | ? | Receiver | ? | ?	| ? |
| poolWaitingTime | 0 | ? | Receiver | ? | ?	| ? |
| retain.attachment.name | false | ? | Receiver | ? | ?	| ? |
| retain.unzip.attachment | false | ? | Receiver | ? | ?	| ? |
| ftp.site | (null) | ? | Receiver | ? | ?	| ? |
| ftp.fileExistenceCheck | false | ? | Receiver | ? | ?	| ? |
