# BlitzTrader Strategy JSON Configuration Documentation

---

## 1. Overview

BlitzTrader strategies are configured using a JSON-based configuration format.

This configuration defines:

* Strategy metadata
* Input parameters
* Output variables
* Commands
* Global commands
* Exchange configuration

---

## 2. Strategy Architecture

```mermaid
flowchart TD

A[C# Strategy Code]
B[Compiled Strategy DLL]
C[Strategy JSON Configuration]
D[Python Strategy Sync Script]
E[MySQL Strategies Table]
F[BlitzTrader Engine]

A --> B
B --> C
C --> D
D --> E
E --> F
```

---

## 3. Strategy JSON Structure

```json
{
  "strategyId": "98e28ed8-89dd-52b6-b456-5e4e1c095e54",
  "strategyName": "StrategyName",
  "assemblyName": "QX.Blitz.Strategy.StrategyName.dll",
  "version": "1.0.0",
  "owner": "OwnerName",
  "category": "Signal",
  "displayName": "Strategy Display Name",
  "description": "Strategy description",
  "strategyType": 1,
  "inputParameters": [],
  "outputVariables": [],
  "commands": [],
  "globalCommands": [],
  "exchangeDetails": []
}
```

---

## 4. Strategy Metadata

| Field        | Description          |
| ------------ | -------------------- |
| strategyId   | Unique identifier    |
| strategyName | Strategy name        |
| assemblyName | DLL name             |
| version      | Version              |
| owner        | Owner                |
| category     | Category             |
| displayName  | UI display name      |
| description  | Strategy description |
| strategyType | Strategy type        |

---

## 5. Input Parameters

Each parameter defines a UI field dynamically.

### 5.1 Structure

```json
{
  "name": "ParamName",
  "value": "value",
  "dataType": "Type",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Description",
  "displayName": "Label",
  "categoryName": "Category",
  "defaultValue": "Default"
}
```

---

## Base Input Parameters

The following parameters are part of the base configuration and are displayed in the UI by default.

<details>
<summary><strong>Base Parameters JSON</strong></summary>

```json
[
  {
    "name": "ActivateProfiling",
    "value": "false",
    "dataType": "Boolean",
    "isVisible": false,
    "isEditable": true,
    "isReadOnly": false,
    "description": "Active Profiling",
    "displayName": "AP",
    "categoryName": "Base",
    "defaultValue": "false"
  },
  {
    "name": "OrderRoutingEnabled",
    "value": "false",
    "dataType": "Boolean",
    "isVisible": false,
    "isEditable": true,
    "isReadOnly": false,
    "description": "Order Routing",
    "displayName": "OR",
    "categoryName": "Base",
    "defaultValue": "false"
  },
  {
    "name": "PublishInterval",
    "value": "1000",
    "dataType": "Int",
    "isVisible": false,
    "isEditable": true,
    "isReadOnly": false,
    "description": "Publish Interval",
    "displayName": "PI",
    "categoryName": "Base",
    "defaultValue": "1000"
  }
]
```
</details>

Description: Base Input Parameters.

![Base UI](images/base-params.png)
---

## 6. Supported Data Types

### 6.1 Int

```json
{
  "name": "IntParam",
  "value": "10",
  "dataType": "Int",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Integer input value",
  "displayName": "Integer Value",
  "categoryName": "Misc",
  "defaultValue": "10"
}
```

Description: Integer value.

![Int UI](images/int.png)

---

### 6.2 Long

```json
{
  "name": "LongParam",
  "value": "1234567890123",
  "dataType": "Long",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Long numeric value",
  "displayName": "Long Value",
  "categoryName": "Misc",
  "defaultValue": "1234567890123"
}
```

Description: Large integer value.

![Long UI](images/long.png)

---

### 6.3 ULong

```json
{
  "name": "ULongParam",
  "value": "1000000000000",
  "dataType": "ULong",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Unsigned long value",
  "displayName": "ULong Value",
  "categoryName": "Misc",
  "defaultValue": "1000000000000"
}
```

Description: Unsigned large numeric value.

![ULong UI](images/ulong.png)

---

### 6.4 Double

```json
{
  "name": "DoubleParam",
  "value": "10.55",
  "dataType": "Double",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Decimal numeric value",
  "displayName": "Decimal Value",
  "categoryName": "Misc",
  "defaultValue": "10.55"
}
```

Description: Decimal numeric value.

![Double UI](images/double.png)

---

### 6.5 Boolean

```json
{
  "name": "BooleanParam",
  "value": "true",
  "dataType": "Boolean",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "True or False flag",
  "displayName": "Enable Feature",
  "categoryName": "Base",
  "defaultValue": "true"
}
```

Description: Boolean value (true/false).

![Boolean UI](images/boolean.png)

---

### 6.6 Char

```json
{
  "name": "CharParam",
  "value": "A",
  "dataType": "Char",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Single character input",
  "displayName": "Single Character",
  "categoryName": "Misc",
  "defaultValue": "A"
}
```

Description: Single character input.

![Char UI](images/char.png)

---

### 6.7 String

```json
{
  "name": "StringParam",
  "value": "HelloWorld",
  "dataType": "String",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Text input value",
  "displayName": "Text Input",
  "categoryName": "Base",
  "defaultValue": "HelloWorld"
}
```

Description: Text input value.

![String UI](images/string.png)

---

### 6.8 ByteArray

```json
{
  "name": "ByteArrayParam",
  "value": "SGVsbG8=",
  "dataType": "ByteArray",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Base64 encoded data",
  "displayName": "File Data",
  "categoryName": "Misc",
  "defaultValue": "SGVsbG8="
}
```

Description: Base64 encoded binary data.

![ByteArray UI](images/bytearray.png)

---

### 6.9 Date

```json
{
  "name": "DateParam",
  "value": "20260109",
  "dataType": "Date",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Date value (YYYY/MM/DD)",
  "displayName": "Date",
  "categoryName": "Misc",
  "defaultValue": "20260109"
}
```

Description:
Format: YYYYMMDD
Displayed in UI as: DD-MM-YYYY

![Date UI](images/date.png)

---

### 6.10 DateTime

```json
{
  "name": "DateTimeParam",
  "value": "20260109 152000",
  "dataType": "DateTime",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "DateTime value (YYYY/MM/DD HH:MM:SS)",
  "displayName": "Date Time",
  "categoryName": "Misc",
  "defaultValue": "20260109 152000"
}
```

Description: Date and time value.

![DateTime UI](images/datetime.png)

---

### 6.11 Time

```json
{
  "name": "TimeParam",
  "value": "152000",
  "dataType": "Time",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Time value (HH:MM:SS)",
  "displayName": "Time",
  "categoryName": "Misc",
  "defaultValue": "152000"
}
```

Description: Time format (HHMMSS).

![Time UI](images/time.png)

---

### 6.12 Enum

```json
{
  "name": "EnumParam",
  "value": "ABC",
  "dataType": "Enum",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Enum values",
  "displayName": "Enum Field",
  "categoryName": "Misc",
  "defaultValue": "{ABC|XYZ}"
}
```

Description: Dropdown selection values.

![Enum UI](images/enum.png)
![Enum UI](images/enum1.png)

---

### 6.13 Sequence

```json
{
  "name": "SequenceParam",
  "value": "0-10|3",
  "dataType": "Sequence",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Sequence range",
  "displayName": "Sequence",
  "categoryName": "Misc",
  "defaultValue": "0-10|3"
}
```

Description: Generates numeric sequence values.

![Sequence UI](images/sequence.png)
![Sequence UI](images/sequence1.png)

---

### 6.14 OrderSide

```json
{
  "name": "OrderSide",
  "value": "Buy",
  "dataType": "OrderSide",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Order side",
  "displayName": "Order Side",
  "categoryName": "Trading",
  "defaultValue": "Buy"
}
```

Description: Toggle between Buy and Sell.

![OrderSide UI](images/orderside.png)

---

### 6.15 OrderType

```json
{
  "name": "OrderType",
  "displayName": "Order Type",
  "categoryName": "Misc",
  "dataType": "OrderType",
  "description": "Order Type",
  "defaultValue": "Limit",
  "value": "Limit",
  "isEditable": true,
  "isVisible": true,
  "isReadOnly": false
}
```

Description: Order execution type.

Supported values:

* Limit
* Market
* StopLimit
* StopMarket

![OrderType UI](images/ordertype.png)
![OrderType UI](images/ordertype1.png)

---

### 6.16 ILeg

```json
{
  "name": "LegParam",
  "value": "1|Buy|100",
  "dataType": "ILeg",
  "isVisible": true,
  "isEditable": true,
  "isReadOnly": false,
  "description": "Leg format",
  "displayName": "Strategy Leg",
  "categoryName": "Misc",
  "defaultValue": "1|Buy|100"
}
```

Description:
Format: quantity | side | price

![ILeg UI](images/ileg.png)

---

### 6.17 ExchangeClientId

```json
{
  "name": "ClientId",
  "value": "ABC123",
  "dataType": "ExchangeClientId",
  "isVisible": true,
  "isEditable": false,
  "isReadOnly": true,
  "description": "Exchange Client Id",
  "displayName": "Client ID",
  "categoryName": "Misc",
  "defaultValue": "ABC123"
}
```

Description: Exchange client identifier.

![Client UI](images/client.png)

---

## 7. Output Variables

```json
{
  "name": "MTM",
  "value": "0",
  "dataType": "Double"
}
```

Represents runtime output values.

---

## 8. Commands

Commands are used to trigger actions from the user interface.

Examples:

* ExecuteBasket
* MoveCloser
* Exit

---

## 9. Exchange Details

Defines exchange configuration for the strategy.

---

## 10. Complete Strategy JSON Example

Below is a complete example of a strategy configuration with input parameters:
<details>
<summary>View JSON</summary>

```json
{
  "strategyId": "98e28ed8-89dd-52b6-b456-5e4e1c095e54",
  "strategyName": "AllDataTypesTest",
  "assemblyName": "QX.Blitz.Strategy.AllTypes.dll",
  "version": "1.0.0",
  "owner": "Rohan",
  "category": "Test",
  "inputParameters": [
    {
      "name": "ActivateProfiling",
      "value": "false",
      "dataType": "Boolean",
      "isVisible": false,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Active Profiling",
      "displayName": "AP",
      "categoryName": "Base",
      "defaultValue": "false"
    },
    {
      "name": "OrderRoutingEnabled",
      "value": "false",
      "dataType": "Boolean",
      "isVisible": false,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Order Routing",
      "displayName": "OR",
      "categoryName": "Base",
      "defaultValue": "false"
    },
    {
      "name": "PublishInterval",
      "value": "1000",
      "dataType": "Int",
      "isVisible": false,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Publish Interval",
      "displayName": "PI",
      "categoryName": "Base",
      "defaultValue": "1000"
    },
    {
      "name": "IntParam",
      "value": "10",
      "dataType": "Int",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Integer input value",
      "displayName": "Integer Value",
      "categoryName": "Misc",
      "defaultValue": "10"
    },
    {
      "name": "LongParam",
      "value": "1234567890123",
      "dataType": "Long",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Long numeric value",
      "displayName": "Long Value",
      "categoryName": "Misc",
      "defaultValue": "1234567890123"
    },
    {
      "name": "ULongParam",
      "value": "1000000000000",
      "dataType": "ULong",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Unsigned long value",
      "displayName": "ULong Value",
      "categoryName": "Misc",
      "defaultValue": "1000000000000"
    },
    {
      "name": "DoubleParam",
      "value": "10.55",
      "dataType": "Double",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Decimal numeric value",
      "displayName": "Decimal Value",
      "categoryName": "Misc",
      "defaultValue": "10.55"
    },
    {
      "name": "BooleanParam",
      "value": "true",
      "dataType": "Boolean",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "True or False flag",
      "displayName": "Enable Feature",
      "categoryName": "Base",
      "defaultValue": "true"
    },
    {
      "name": "CharParam",
      "value": "A",
      "dataType": "Char",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Single character input",
      "displayName": "Single Character",
      "categoryName": "Misc",
      "defaultValue": "A"
    },
    {
      "name": "StringParam",
      "value": "HelloWorld",
      "dataType": "String",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Text input value",
      "displayName": "Text Input",
      "categoryName": "Base",
      "defaultValue": "HelloWorld"
    },
    {
      "name": "ByteArrayParam",
      "value": "SGVsbG8=",
      "dataType": "ByteArray",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Base64 encoded data",
      "displayName": "File Data",
      "categoryName": "Misc",
      "defaultValue": "SGVsbG8="
    },
    {
      "name": "DateParam",
      "value": "20260109",
      "dataType": "Date",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Date value (YYYY-MM-DD)",
      "displayName": "Date",
      "categoryName": "Misc",
      "defaultValue": "20260109"
    },
    {
      "name": "DateTimeParam",
      "value": "20260109 152000",
      "dataType": "DateTime",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "DateTime value (YYYY-MM-DD HH:MM:SS)",
      "displayName": "Date Time",
      "categoryName": "Misc",
      "defaultValue": "20260109 152000"
    },
    {
      "name": "TimeParam",
      "value": "152000",
      "dataType": "Time",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Time value (HH:MM:SS)",
      "displayName": "Time",
      "categoryName": "Misc",
      "defaultValue": "152000"
    },
    {
      "name": "EnumParam",
      "value": "ABC",
      "dataType": "Enum",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Enum values",
      "displayName": "Enum Field",
      "categoryName": "Misc",
      "defaultValue": "{ABC|XYZ}"
    },
    {
      "name": "OrderSide",
      "value": "Buy",
      "dataType": "OrderSide",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Order side",
      "displayName": "Order Side",
      "categoryName": "Trading",
      "defaultValue": "Buy"
    },
    {
      "name": "ClientId",
      "value": "ABC123",
      "dataType": "ExchangeClientId",
      "isVisible": true,
      "isEditable": false,
      "isReadOnly": true,
      "description": "Exchange Client Id",
      "displayName": "Client ID",
      "categoryName": "Misc",
      "defaultValue": "ABC123"
    },
    {
      "name": "SequenceParam",
      "value": "0-10|3",
      "dataType": "Sequence",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Sequence range",
      "displayName": "Sequence",
      "categoryName": "Misc",
      "defaultValue": "0-10|3"
    },
    {
        "name": "OrderType",
        "displayName": "Order Type",
        "categoryName": "Misc",
        "dataType": "OrderType",
        "description": "Order Type",
        "defaultValue": "Limit",
        "value": "Limit",
        "isEditable": true,
        "isVisible": true,
        "isReadOnly": false
    },
    {
      "name": "LegParam",
      "value": "1|Buy|100",
      "dataType": "ILeg",
      "isVisible": true,
      "isEditable": true,
      "isReadOnly": false,
      "description": "Leg format",
      "displayName": "Strategy Leg",
      "categoryName": "Misc",
      "defaultValue": "1|Buy|100"
    }
  ],
  "iVObjects": [
    {
      "isTradable": true,
      "description": "Futures Instrument",
      "instrumentId": 0,
      "iVObjectsName": "FuturesIV",
      "instrumentType": "All",
      "requiredMarketDataType": "All",
      "requiredOrderEventType": "All"
    }
  ],
  "outputVariables": [
    {
      "name": "MTM",
      "value": "0.0",
      "dataType": "Double"
    },
    {
      "name": "Status",
      "value": "RUNNING",
      "dataType": "String"
    }
  ],
  "commands": [
    {
      "id": "2327BCA6-279A-47D4-AC19-AC7A5F24F66E",
      "name": "ExecuteHedgeBasket",
      "commandInputParameters": [
        {
          "name": "InstrumentId_1",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "OrderQty_1",
          "value": "1",
          "dataType": "Int"
        },
        {
          "name": "OrderPrice_1",
          "value": "1",
          "dataType": "Double"
        },
        {
          "name": "OrderSide_1",
          "value": "Buy",
          "dataType": "OrderSide"
        },
        {
          "name": "InstrumentId_2",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "OrderQty_2",
          "value": "1",
          "dataType": "Int"
        },
        {
          "name": "OrderPrice_2",
          "value": "1",
          "dataType": "Double"
        },
        {
          "name": "OrderSide_2",
          "value": "Buy",
          "dataType": "OrderSide"
        },
        {
          "name": "InstrumentId_3",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "OrderQty_3",
          "value": "1",
          "dataType": "Int"
        },
        {
          "name": "OrderPrice_3",
          "value": "1",
          "dataType": "Double"
        },
        {
          "name": "OrderSide_3",
          "value": "Buy",
          "dataType": "OrderSide"
        },
        {
          "name": "InstrumentId_4",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "OrderQty_4",
          "value": "1",
          "dataType": "Int"
        },
        {
          "name": "OrderPrice_4",
          "value": "1",
          "dataType": "Double"
        },
        {
          "name": "OrderSide_4",
          "value": "Buy",
          "dataType": "OrderSide"
        }
      ]
    },
    {
      "id": "2327BCA6-279A-47D4-AC19-AC7A5F23F66E",
      "name": "ExecuteBasket",
      "commandInputParameters": [
        {
          "name": "InstrumentId_1",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "OrderQty_1",
          "value": "1",
          "dataType": "Int"
        },
        {
          "name": "OrderPrice_1",
          "value": "1",
          "dataType": "Double"
        },
        {
          "name": "OrderSide_1",
          "value": "Buy",
          "dataType": "OrderSide"
        },
        {
          "name": "InstrumentId_2",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "OrderQty_2",
          "value": "1",
          "dataType": "Int"
        },
        {
          "name": "OrderPrice_2",
          "value": "1",
          "dataType": "Double"
        },
        {
          "name": "OrderSide_2",
          "value": "Buy",
          "dataType": "OrderSide"
        }
      ]
    },
    {
      "id": "2327BCA6-279A-47D4-AC19-AC7A5F23F67E",
      "name": "MoveAway",
      "commandInputParameters": [
        {
          "name": "InstrumentId",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "Percentage",
          "value": "1",
          "dataType": "Int"
        },
        {
          "name": "OrderSide",
          "value": "Buy",
          "dataType": "OrderSide"
        }
      ]
    },
    {
      "id": "2327BCA6-279A-47D4-AC19-AC7A5F23F68E",
      "name": "MoveCloser",
      "commandInputParameters": [
        {
          "name": "InstrumentId",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "Percentage",
          "value": "1",
          "dataType": "Int"
        },
        {
          "name": "OrderSide",
          "value": "Buy",
          "dataType": "OrderSide"
        }
      ]
    },
    {
      "id": "2327BCA6-279A-47D4-AC19-AC7A5F23F69E",
      "name": "Add",
      "commandInputParameters": [
        {
          "name": "InstrumentId",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "Percentage",
          "value": "1",
          "dataType": "Int"
        },
        {
          "name": "OrderSide",
          "value": "Buy",
          "dataType": "OrderSide"
        }
      ]
    },
    {
      "id": "2327BCA6-279A-47D4-AC19-AC7A5F23F70E",
      "name": "Exit",
      "commandInputParameters": [
        {
          "name": "InstrumentId",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "Percentage",
          "value": "1",
          "dataType": "Int"
        },
        {
          "name": "OrderSide",
          "value": "Buy",
          "dataType": "OrderSide"
        }
      ]
    },
    {
      "id": "2327BCA6-279A-47D4-AC19-AC7A5F23F71E",
      "name": "SetStopLoss",
      "commandInputParameters": [
        {
          "name": "InstrumentId",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "StopLossPercentage",
          "value": "0.0",
          "dataType": "Double"
        },
        {
          "name": "OrderSide",
          "value": "Buy",
          "dataType": "OrderSide"
        }
      ]
    },
    {
      "id": "2327BCA6-279A-47D4-AC19-AC7A5F23F72E",
      "name": "SetTrailingStopLoss",
      "commandInputParameters": [
        {
          "name": "InstrumentId",
          "value": "0",
          "dataType": "Double"
        },
        {
          "name": "TrailingStopLoss",
          "value": "0.0",
          "dataType": "Double"
        },
        {
          "name": "OrderSide",
          "value": "Buy",
          "dataType": "OrderSide"
        }
      ]
    },
    {
      "id": "2327BCA6-279A-47D4-AC19-AC7A5F23F73E",
      "name": "CancelOpenOrder",
      "commandInputParameters": [
        {
          "name": "InstrumentId",
          "value": "0",
          "dataType": "Double"
        }
      ]
    }
  ],
  "isDeleted": 0,
  "controls": [
    {
      "name": "IndexList",
      "value": "NIFTY 50|NIFTY BANK"
    }
  ],
  "createdAt": "2026-03-25T11:18:09",
  "description": "Testing all supported datatypes",
  "strategyType": "1",
  "checksum": "6d55c4274f1f9a98fc0c66ad8a19a2c8f128b511e4038bac98777001fa5e5dea",
  "displayName": "All Data Types Strategy",
  "updatedAt": "2026-03-31T06:19:29",
  "updatedBy": "System",
  "globalCommands": [
    {
      "name": "SquareOff All",
      "referenceCommand": "ExecuteTrade"
    }
  ],
  "exchangeDetails": [
    {
      "algoId": "123456789",
      "algoCategoryId": "123654789123",
      "exchangeSegment": "NSECM"
    },
    {
      "algoId": "123456789000",
      "algoCategoryId": "12365478912300",
      "exchangeSegment": "BSECM"
    }
  ]
}
```
</details>

Description: Complete JSON.

![Complete UI](images/complete.png)

---

## 11. Important Rules

* All values must be provided as strings
* Data types must match exactly
* Invalid data types will result in instance creation failure

---

## 12. Conclusion

* JSON configuration controls both UI and backend behavior
* UI components are dynamically generated
* Strict validation rules must be followed

---
