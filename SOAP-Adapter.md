_N.B. Данные параметры адаптера доступны и корректно работают в зависимости от версии, SP и PL компонент системы. Просьба не ругать авторов, если ваша версия компонент ниже требуемого_

_N.B. Минимальная версия SP указана ниже для каждой версии NetWeaver. Отражён минимальный SP, который содержит указанную функциональность. Функциональность может быть доступна только начиная с определённого PL в рамках указанной или последующих SP. Детали применимости -- см. релевантные ноты_

| Parameter | Default | Description | Direction | NW 7.31 | NW 7.40 | NW 7.50 |
| --- | --- | --- | --- | --- | --- | --- | 
| [XMBWS.SniImplementation](#XMBWS-SniImplementation) | false | [2985196](https://me.sap.com/notes/2985196) |  Receiver | ※ | ※ | SP015 |


# XMBWS.SniImplementation

## Symptom

When SOAP adapter is configured at receiver side in a synchronous scenario to call the services of an external partner via https with Proxy configured. The partner declines the calls with response code 400 due to handshake failure. The calls were rejected because SOAP adapter is not providing the correct FQDN in the SNI TLS server extension. Instead of target host the external partner receives the FQDN of the proxy server configured in SOAP receiver channel, as SNI target.


## Reason and Prerequisites

Special Development.

When SOAP receiver channel is configured in HTTPS mode with Proxy setup.

## Solution

Please configure the parameter ﻿**XMBWS.SniImplementation** with value **true** in module tab under XISOAPAdapterBean to activate the feature. By default the value is **false**.