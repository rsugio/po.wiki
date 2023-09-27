SAP Secure Connectivity Addon SFTP Adapter

_N.B. Данные параметры адаптера доступны и корректно работают в зависимости от версии, SP и PL компонент системы. Просьба не ругать авторов, если ваша версия компонент ниже требуемого_

_N.B. Минимальная версия SP указана ниже для каждой версии NetWeaver. Отражён минимальный SP, который содержит указанную функциональность. Функциональность может быть доступна только начиная с определённого PL в рамках указанной или последующих SP. Детали применимости -- см. релевантные ноты_

Описанные ниже параметры ведутся через табличную настройку, скрытую за опцией Advanced Parameters.

| Parameter | Default | Note | Direction | NW 7.31 | NW 7.40 | NW 7.50 |
| --- | --- | --- | --- | --- | --- | --- | 
| addDefaultFileExtension | false | ? | ? | ? | ? | ? | 
| skipRemoteDirCheck | false | ? | ? | ? | ? | ? | 
| receiveBufferSize | 65535 | ? | ? | ? | ? | ? | 
| oscomamnd.trace | false | ? | ? | ? | ? | ? | 
| duplicateCheckPersist | 20160 | ? | ? | ? | ? | ? | 
| usePathForLs | false | ? | ? | ? | ? | ? | 
| ignore.error.cd | false | ? | ? | ? | ? | ? | 
| ignore.error.ls | false | ? | ? | ? | ? | ? | 
| ignore.error.pwd | false | ? | ? | ? | ? | ? | 
| file.encoding | UTF-8 | ? | ? | ? | ? | ? | 
| retain.attachment.name | false | ? | ? | ? | ? | ? | 
| connection.mode.permanent | false | ? | ? | ? | ? | ? | 
| auth.method.privatekey | false | ? | ? | ? | ? | ? | 
| privatekey.view | (null) | ? | ? | ? | ? | ? | 
| temp.file.name | (null) | ? | ? | ? | ? | ? | 
| temp.file.msgid | false | ? | ? | ? | ? | ? | 
| temp.file.timestamp | false | ? | ? | ? | ? | ? | 
| temp.asma | false | ? | ? | ? | ? | ? | 
| privatekey.entry | (null) | ? | ? | ? | ? | ? | 
| add.default.file.extension | false | ? | ? | ? | ? | ? | 
| skip.path.separator | false | ? | ? | ? | ? | ? | 
| skip.directory.check | false | ? | ? | ? | ? | ? | 
| bulkrequest.count | 16 | ? | ? | ? | ? | ? | 
| check.resource.int | false | ? | ? | ? | ? | ? | 
| removeProcessedFiles | false | ? | ? | ? | ? | ? | 
| targetFileValidationTimeout | 300000 | ? | ? | ? | ? | ? | 
| enableXMLParserSecurity | true | ? | ? | ? | ? | ? | 
| encodingFormat | UTF-8 | ? | ? | ? | ? | ? | 
| enableZlibCompression | false | ? | ? | ? | ? | ? | 
| customPreferredAuthentication | gssapi-with-mic,publickey,keyboard-interactive,password | ? | ? | ? | ? | ? | 
| enableFCCImprovised | false | ? | ? | ? | ? | ? | 
| encodingScheme | UTF-8 | ? | ? | ? | ? | ? | 
| attachmentName.overwrite | false | ? | ? | ? | ? | ? | 
| retain.unzip.name | false | ? | ? | ? | ? | ? | 
| checkChunkInterrupted | false | ? | ? | ? | ? | ? | 
| triggerFileOption | false | ? | ? | ? | ? | ? | 
| maxFilesPerPolling | -1 | ? | ? | ? | ? | ? | 
| archiveXMLContent | false | ? | ? | ? | ? | ? | 
| changeFileEncoding | false | ? | ? | ? | ? | ? | 

