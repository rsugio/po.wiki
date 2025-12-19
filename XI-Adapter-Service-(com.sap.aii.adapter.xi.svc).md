_N.B. Данные параметры адаптера доступны и корректно работают в зависимости от версии, SP и PL компонент системы. Просьба не ругать авторов, если ваша версия компонент ниже требуемого_

_N.B. Минимальная версия SP указана ниже для каждой версии NetWeaver. Отражён минимальный SP, который содержит указанную функциональность. Функциональность может быть доступна только начиная с определённого PL в рамках указанной или последующих SP. Детали применимости -- см. релевантные ноты_

| Parameter | Default | Description | Area | NW 7.31 | NW 7.40 | NW 7.50 |
| --- | --- | --- | --- | --- | --- | --- | 
| [multiMapCompatibilityMode](#note-1843122) | false | [1843122](https://me.sap.com/notes/1843122) |  Mapping | SP006 | SP002	| SP000 |
| [retainMessagesTag](#note-2825459) | false |[2825459](https://me.sap.com/notes/2825459) |  Mapping | ※ | ※	| SP014 |
| [allowNonUTF8Payloads](#note-3021149) | false | [3021149](https://me.sap.com/notes/3021149) |  Mapping  | ※ | ※	| SP014 |
| [existsOperatorCompatibilityMode](#note-1354905) | false | [1354905](https://me.sap.com/notes/1354905) |  Routing  | SP000 | SP000	| SP000 |
| [maxNumberRegisteredParentContexts](#note-1678427) | 128 | [1678427](https://me.sap.com/notes/1678427) |  Routing  | SP002 | SP000	| SP000 |
| [allowCDATAinConditions](#note-3045128) | false | [3045128](https://me.sap.com/notes/3045128) |  Routing  | ※ | ※	| SP016 |



# Note 1843122

## Symptom

You are running an Integrated Configuration scenario that makes use of an operation mapping of type multi-mapping. The standard behavior of the AAE for messages that are sent to a multi-mapping program is to wrap the message payload into the multi message structure ( `<sxi:Messages xmlns:sxi="http://sap.com/xi/XI/SplitAndMerge"><sxi:Message1>...` ).

In your use case you have the requirement to process the payload in the first step of the multi mapping program without being wrapped in the multi message structure. This can be the case for example if the input payload is a binary file, which is converted in the first mapping step.

Your scenario is failing at runtime, because your multi mapping program is expecting the "pure" payload, but it gets the payload wrapped in the multi message structure. It is also possible that the very same scenario with the same mapping is running fine if it is deployed as classical scenario.

 
## Reason and Prerequisites

In a classical scenario there is a special handling for binary payloads when they are sent to a multi mapping. A payload is considered to be "binary" if it is lacking an xml prolog. These payloads are not wrapped into the multi message structure before they are sent to the actual mapping program.

If a binary payload is sent to a multi mapping program, it is the full responsibility of the mapping program to care about conversion of the binary payload and to wrap it into the multi message structure, if this is required by a subsequent mapping step.

This note is relevant for you, if you want to use a multi mapping program in an Integrated Configuration, which expects a binary payload as input. This could be an existing multi mapping program that is used successfully in a classical scenario.

## Solution

To provide compatibility to Multi Mappings in classical scenarios, the special handling of binary input payloads (as described in the Prerequisites section) is now available for Integrated Configurations as well.

Before it can be used in an Integrated Configuration, the Correction for your Support Package release as described in the Patch Level section of this note needs to be installed. Additionally, the following parameter needs to be set before the binary payload handling is active:

For the XI Adapter Service (**com.sap.aii.adapter.xi.svc**), there is a service property **xiadapter.mapping**. This property takes a list of comma-separated name-value-pairs. If this list is empty or doesn't contain the name **multiMapCompatibilityMode**, then the possibility of using binary payloads without being wrapped in the multi message envelope in multi mappings is switched off (which is the default). To enable this possibility, either add the following entry to the property value: **multiMapCompatibilityMode=true**.

This property is online-modifiable, meaning you don't have to restart the service and the change is effective immediately for each message, which is sent to a multimapping after activation of the property change.

Please note that this property will globally change the behavior when binary payloads are sent to a multi mapping. It will be relevant for all scenarios, which makes use of a multi mapping and to which a message with a binary payload is sent.

# Note 2825459

## Symptom

You have configured an ICO/IFlow with a Multi-Mapping program. The Multi-Structure Document which is returned by your Multi-Mapping program contains "Messages" tags (`<Messages>`) in the user content (that means: within a `<MessageX>` tag of namespace `http://sap.com/xi/XI/SplitAndMerge`). The `Messages` tag in the user content has a different namespace than `http://sap.com/xi/XI/SplitAndMerge`, or no namespace at all.

When the ICO/IFlow is triggered, the messages after the Mapping step are unexpectedly lacking the "Messages" tag in their payloads.


## Reason and Prerequisites

This note is only applicable, if you are using a Multi Mapping program which creates a Multi Structure Document as result, in which one or more `<Messages>` tags outside of the `http://sap.com/xi/XI/SplitAndMerge` namespace are present.

Due to a program error, the namespaces are not considered when the Multi Structure Document returned by the Multi Mapping program is being handled to create the resulting messages. Therefore, `<Messages>` tags in the user content are cut out and the resulting messages are created with an incomplete payload.

## Solution

This problem is solved by a source code correction.

The patch delivered with this note provides a configuration option so that the mapping service retains `<Messages>` tags in the user content, outside of the `http://sap.com/xi/XI/SplitAndMerge` namespace. After the patch has been applied, the following configuration needs to be added:

The value **retainMessagesTag=true** needs to be added to the value of the service property **xiadapter.mapping** of service **XPI Adapter: XI**. Please be aware: The value of the **xiadapter.mapping** property is configured as a comma-separated list of name/value pairs.

It is not required to restart the system after the service property **xiadapter.mapping** has been changed. After it has been saved it is considered for all subsequent messages.

# Note 3021149

## Symptom

You have a multi-mapping scenario with a source payload that in non-UTF encoded. You observe that after the multimapping split, the special characters are re-encoded in UTF-8 and therefore lost. The functionality works in classical (dual stack) scenarios.


## Reason and Prerequisites

This is a missing functionality in Java only PI scenarios (ICO/IFlow). The implementation is done with program change.

## Solution

The implementation is done with program change. Apply the change with the new SP level of SAP NetWeaver PI/PO.

The default behavior is that multi-mapping splits works with UTF-8 encoding only.

In case you need to perform multi-mapping splits with non-UTF8 originally encoded payloads, set the following property of the service XPI Adapter: XI:

	xiadapter.mapping -> allowNonUTF8Payloads=true

In case there is already a value set for this property, add a comma (,) and append the value **allowNonUTF8Payloads=true**


# Note 1354905 

## Symptom

You have configured Conditions in an Integrated Configuration and you made use of the "Exists"-Operator within one of the Conditions.
At runtime, this scenario will fail for messages with non-xml payloads (for example: an empty payload) with an error like
`com.sap.engine.interfaces.messaging.api.exception.MessagingException: Receiver Determination failed for message <your message id>(OUTBOUND)` (or a similar error, depending on where the condition in question is configured)

You are expecting, that a Condition featuring the Exist Operator would be evaluated to false in case of non-xml payloads instead of a failure of the whole Condition Evaluation. For example, because you are migrating a "classical" scenario to the Advanced Adapter Engine, which formerly was running fine on the Integration Engine.

## Reason and Prerequisites

Due to historical reasons, the Exists Operator implementation in the Integration Engine will evaluate it's condition to **false**, if the payload against which it shall be evaluated, is a non-xml payload. All other operators, for example the "Equals" operator will fail and throw an exception, if it is issued against a non-xml payload.

The Implementation of the operators on the Adavance Adapter Engine (and thus for Integrated Configurations) is harmonized in that way, that all operators, which shall be evaluated against a non-xml payload will fail and throw an exception (meaning that the whole Receiver or Interface Determination, in which the condition is used, will fail).

Even though the Advanced Adapter Engine doesn't provide binary compatibility for classical scenarios, it was thought that there should be a way to also support the migration of classical scenarios, which rely on the special behaviour of the Exists Operator to allow evaluations against non-xml payloads. Therefore, this note describes the so-called "Exists Operator compatibility mode" of the Advanced Adapter Engine's routing implementation. This special development is available with the SP4 shipment of PI 7.11.

## Solution

The EXISTS operator compatibility mode is a switch to globally change the behaviour of the EXISTS operator with regard to the handling of non-xml payloads. By default, the EXISTS operator compatibility mode is switched off, meaning all conditions which feature the Exists operator and which are to be evaluated against non-xml payloads will fail and propagate this failure to component which is using the consition evaluation (for example: receiver determination - then this receiver determination will fail).

If the EXISTS operator compatibility mode is switched on, the behaviour of ALL conditions which feature the Exists Operator will change, if they are to be evaluated against a non-xml payload: in this case, the evaluation won't fail, but simply will return **false** as result of the condition evaluation.

The EXISTS operator compatibility mode can be changed by adjusting a property of the **XI Adapter Service (com.sap.aii.adapter.xi.svc)** to include **existsOperatorCompatibilityMode=true**. This service features a property **xiadapter.routing**. This property takes a list of comma-separated name-value pairs. 

This property is online-modifyable, meaning you don't have to restart the service and the change is effective immediately for every condition evaluation started after the activation of the property.
Please note, that this property will globally change the behaviour of the EXISTS operator when being evaluated against non-xml payloads. So it will be relevant for all scenarios which make use of the EXISTS operator.


# Note 1678427

## Symptom

The issue is reproduced in Advanced Adapter Engine scenarios (Integrated Configuration scenarios) for EOIO (Exactly Once In Order) messages when mode with persistency of message version (for example 3 - **MODE_STORE_AND_RETURN**) is configured for steps (stages) before receiver determination, i.e. for stages **BI** and / or **VI**. In such cases, if there are no predecessor messages in the adapter engine, for example predecessor messages have already been removed by the archive and/or delete jobs, the new messages pass the steps before the receiver determination and are put in Holding status (HOLD status) at the step after the receiver determination (usually this is step "MS").

When you search for messages for the same sequence id, all messages are in Holding (HOLD) status and there are no messages with errors (NDLV status). Only after manual retries (as many as the configured subsequent steps with persistency of message version) of the first message (the message with lowest sequence number available), the sequence can run through the adapter engine.


## Reason and Prerequisites

Prerequisites:

1. Your scenario is running on the Advanced Adapter Engine (i.e. you are using Integrated Configuration/s).
2. Delivery Semantics of messages is EOIO.
3. You have configured persistency of message versions for steps before receiver determination - i.e. for steps **BI** and **VI**.

Reason:

The serialization context of EOIO messages (defining the EOIO sequence together with the sequence number) is calculated at runtime for message specific properties (such as protocol and direction), the sequence id and the receiver information. The root cause of the issue is that the receiver information is not available at steps before receiver determination (namely steps **BI** and **VI**). If persistency of message versions is configured for these steps the EOIO messages have two different serialization contexts before and after the receiver determination step. In such cases the sequence is preserved but no direct predecessor could be found for the combination of the sequence number for the 'old' serialization context (without receiver information) and the 'new' serialization context.

## Solution

The issue is resolved by code correction. It consists of the following:

If persistency of message versions is configured for steps before the receiver determination, when the receiver determination is performed the message is assigned a new sequence number according to the 'new' serialization context containing also the receiver information. The order is preserved and the messages are processed by their receiver information.

The message is also registered in the Messaging System so that when the first message in the sequence is processed successfully (status DLVD), the next message, even if still with the 'old' serialization context is restarted. If the successor message is in Holding (HOLD) status it is restarted automatically by administrative action.

The mapping between the 'old' and 'new' serialization contexts and their corresponding sequence ids is done by the Messaging System at runtime. This information is not persisted. Because of that there is no automatic restart of EOIO messages on server (node) failover or restart. In such cases sequences have to be restarted manually. The same is true if the first message in the sequence is restarted after being put to NDLV status (its processing was first terminated due to an error) - then also the successor message in status Holding (HOLD) should be restarted manually.

Per default the number of mappings kept in memory between 'old' and 'new' serialization contexts is restricted to 128. If you have a higher number of parallel EOIO queues (e.g. due to serialization on Material Number) and use staging in steps **BI** and **VI** this might not be sufficient. To overcome this you can adapt the parameter **xiadapter.routing** of **XI Adapter Service (com.sap.aii.adapter.xi.svc)** by adding the entry (the parameter **xiadapter.routing** takes a comma-separated value list) **maxNumberRegisteredParentContexts=<number>**.

# Note 3045128 

## Symptom

In a scenario with conditional receiver determination (without Simple XPATH processing), where the values to be checked in the payload are in a CDATA section, the routing fails with the following error:

"Receiver Determination did not find any receivers at all"


## Reason and Prerequisites

CDATA section values should be treated as real values according to the standards, so with this SAP Note the possibility of conditions based on CDATA sections are already possible. In order to keep the backward compatibility, we keep the default behavior as it is, i.e. the scenario fails as described by default.

## Solution

In order to switch on the possibility to process conditions with CDATA, set the following property to service **XPI Adapter: XI**:

Find the property **xiadapter.routing**. Add comma separated the value: **allowCDATAinConditions=true**. If the value is empty up to now, set it to **allowCDATAinConditions=true**.

The property is online modifiable.