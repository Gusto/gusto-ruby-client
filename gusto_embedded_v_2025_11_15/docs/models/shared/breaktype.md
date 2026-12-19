# BreakType

The type of break the rule requires. Currently `meal` or `rest`; more values may be added, so handle unrecognized values.

## Example Usage

```ruby
require "gusto_embedded_client_v_2025_11_15"

value = BreakType::MEAL

# Open enum: use .deserialize() to create instances from custom string values
custom = BreakType.deserialize("custom_value")
```


## Values

| Name   | Value  |
| ------ | ------ |
| `MEAL` | meal   |
| `REST` | rest   |