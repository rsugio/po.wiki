_N.B. Данные параметры адаптера доступны и корректно работают в зависимости от версии, SP и PL компонент системы. Просьба не ругать авторов, если ваша версия компонент ниже требуемого_

_N.B. Минимальная версия SP указана ниже для каждой версии NetWeaver. Отражён минимальный SP, который содержит указанную функциональность. Функциональность может быть доступна только начиная с определённого PL в рамках указанной или последующих SP. Детали применимости -- см. релевантные ноты_

Описанные ниже параметры ведутся через табличную настройку, скрытую за опцией *Advanced Mode*.

| Parameter | Default | Note | Direction | NW 7.31 | NW 7.40 | NW 7.50 |
| --- | --- | --- | --- | --- | --- | --- | 
| driver:\<anything> | - | 2451273 | Sender/Receiver | SP000 | SP000	| SP000 |
| replaceSysName | false | ? | Sender/Receiver | ? | ?	| ? |
| sqlquerytimeout | 0 | ? | Sender/Receiver | ? | ?	| ? |
| maskConnectionURL | Y | ? | Sender/Receiver | ? | ?	| ? |
| batchMode | false | ? | Receiver | ? | ?	| ? |
| logSQLStatement | false | ? | Receiver | ? | ?	| ? |
| lazyConnection | false | ? | Receiver | ? | ?	| ? |
| poolWaitingTime | 5000 / 0 *(see below)* | ? | Receiver | ? | ?	| ? |
| sqlBindMode | false | ? | Receiver | ? | ?	| ? |
| dateWithBindMode | false | ? | Receiver | ? | ?	| ? |
| escQuote | false | ? | Receiver | ? | ?	| ? |
| noOfRetries | 0 | ? | Receiver | ? | ?	| ? |
| msgLimit | false | ? | Sender | ? | ?	| ? |
| msgLimitErrorInterval | -1 | ? | Sender | ? | ?	| ? |
| maxMsgSize | -1 | ? | Sender | ? | ?	| ? |
| maxRowSize | -1 | ? | Sender | ? | ?	| ? |
| treatNumericAsDecimal | false | ? | Sender | ? | ?	| ? |
| treatAsBigDecimal | false | ? | Sender | ? | ?	| ? |
| dbEncoding | false | ? | Sender | ? | ?	| ? |
| docName | resultset | ? | Sender | ? | ?	| ? |
| docNamespace | (empty) | ? | Sender | ? | ?	| ? |
| lockWait | 10000 | ? | Sender | ? | ?	| ? |
| normalizeColumnNames | false | ? | Sender | ? | ?	| ? |
| pollIntervalAfterEmptyQuery | -1 | ? | Sender | ? | ?	| ? |
| taskTimeout | -1 | ? | Sender | ? | ?	| ? |
| emptyResult | false | ? | Sender | ? | ?	| ? |
| dateWithMsgLimit | false | ? | Sender | ? | ?	| ? |
| connectionTest | false | ? | Sender | ? | ?	| ? |
| killConnectionOnStop | false | ? | Sender | ? | ?	| ? |
| clusterSyncMode | scheduler | ? | Sender | ? | ?	| ? |

Если Advanced Mode выключен, то по умолчанию poolWaitingTime = 0. Если Advanced Mode включен, то poolWaitingTime = 5000. 