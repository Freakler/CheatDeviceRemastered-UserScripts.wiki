# LCS Opcodes Documentation

Here you can see all **usable opcodes** for _GTA: LCS_!
(For now there's only the variable related opcodes)

# Opcodes

## Variables

### Creating Variables with "Defined Values"

| Opcode      | Arguments | Description|
|:---:        |    :----:   |:---:|
| 0004: %globalvar = %int      | Global Variable Name ($), Integer     | Store an integer in a Global Variable |
| 0005: %globalvar = %flt      | Global Variable Name ($), Float     | Store a float in a Global Variable |
| 0006: TIMERA = %int      | Integer    | Store a Timer (?) |
| 0007: %localvar = %int      | Local Variable Name (@), Integer    | Store an integer (not sure) in a Local Variable |
| --------     | --------     | --------   |
| 0084: %globalvar = %globalvar     | Global Variable Name ($), Global Variable Name ($, INT)    | Store an integer stored in a Global Variable in to antoher Global Variable |
| 0085: %localvar = %localvar     | Local Variable Name (@), Local Variable Name (@, INT)    | Store an integer stored in a Local Variable in to antoher Local Variable |
| 0086: %globalvar = %globalvar     | Global Variable Name ($), Global Variable Name ($, FLOAT)    | Store a float stored in a Global Variable in to antoher Global Variable |
| 0087: %localvar = %localvar     | Local Variable Name (@), Local Variable Name (@, FLOAT)    | Store a float stored in a Local Variable in to antoher Local Variable |
| 0088: %globalvar = %localvar     | Global Variable Name ($), Local Variable Name (@, FLOAT)    | Store a float stored in a Local Variable in to a Global Variable |
| 0089: %localvar = %globalvar     | Local Variable Name (@), Global Variable Name ($, FLOAT)    | Store a float stored in a Global Variable in to a Local Variable |
| 008A: %globalvar = %localvar     | Global Variable Name ($), Local Variable Name (@, INT)    | Store an integer stored in a Local Variable in to a Global Variable |
| 008B: %localvar = %globalvar     | Local Variable Name (@), Global Variable Name ($, INT)    | Store an integer stored in a Global Variable in to a Local Variable |
| --------     | --------     | --------   |
| 04B3: %globalvar = %int      | Global Variable Name ($), Integer     | Same as Opcode 0004 |
| 04B4: %localvar = %int      | Local Variable Name (@), Integer     | Same as Opcode 0007 |


### Modifiying the value inside Variables

| Opcode      | Arguments | Description|
|:---:        |    :----:   |:---:|
| 0008: %globalvar += %int | Global Variable Name ($), Integer | Add an integer to the current value stored in the Global Variable|
| 0009: %globalvar += %flt | Global Variable Name ($), Float | Add a float to the current value stored in the Global Variable|
| 000A: %localvar += %int | Local Variable Name (@), Integer | Add an integer to the current value stored in the Local Variable|
| 000B: %localvar += %flt | Local Variable Name (@), Float | Add a float to the current value stored in the Local Variable|
| --------     | --------     | --------   |
| 000C: %globalvar -= %int | Global Variable Name ($), Integer | Subtract an integer to the current value stored in the Global Variable|
| 000D: %globalvar -= %flt | Global Variable Name ($), Float | Subtract a float to the current value stored in the Global Variable|
| 000E: %localvar -= %int | Local Variable Name (@), Integer | Subtract an integer to the current value stored in the Local Variable|
| 000F: %localvar -= %flt | Local Variable Name (@), Float | Subtract a float to the current value stored in the Local Variable|
| --------     | --------     | --------   |
| 0010: %globalvar *= %int | Global Variable Name ($), Integer | Multiply the current value stored in the Global Variable by an integer|
| 0011: %globalvar *= %flt | Global Variable Name ($), Float | Multiply the current value stored in the Global Variable by an float|
| 0012: %localvar *= %int | Local Variable Name (@), Integer | Multiply the current value stored in the Local Variable by an integer|
| 0013: %localvar *= %flt | Local Variable Name (@), Float | Multiply the current value stored in the Local Variable by an float|
| --------     | --------     | --------   |
| 0014: %globalvar /= %int | Global Variable Name ($), Integer | Divide the current value stored in the Global Variable by an integer|
| 0015: %globalvar /= %flt | Global Variable Name ($), Float | Divide the current value stored in the Global Variable by a float|
| 0016: %localvar /= %int | Local Variable Name (@), Integer | Divide the current value stored in the Local Variable by an integer|
| 0017: %localvar /= %flt | Local Variable Name (@), Float | Divide the current value stored in the Local Variable by a float|
| --------     | --------     | --------   |
| 0058: %globalvar += %globalvar | Global Variable Name ($), Global Variable Name ($, INT) | Add the value (INT) stored in the Second Global Variable to the First Global Variable|
| 0059: %globalvar += %globalvar | Global Variable Name ($), Global Variable Name ($, FLOAT) | Add the value (FLOAT) stored in the Second Global Variable to the First Global Variable|
| 005A: %localvar += %localvar | Local Variable Name (@), Local Variable Name (@, INT) | Add the value (INT) stored in the Second Local Variable to the First Local Variable|
| 005B: %localvar += %localvar | Local Variable Name (@), Local Variable Name (@, FLOAT) | Add the value (FLOAT) stored in the Second Local Variable to the First Local Variable|
| 005C: %localvar += %globalvar | Local Variable Name (@), Global Variable Name ($, INT) | Add the value (INT) stored in the Global Variable to the Local Variable|
| 005D: %localvar += %globalvar | Local Variable Name (@), Global Variable Name ($, FLOAT) | Add the value (FLOAT) stored in the Global Variable to the Local Variable|
| 005E: %globalvar += %localvar | Global Variable Name ($), Local Variable Name (@, INT) | Add the value (INT) stored in the Local Variable to the Global Variable|
| 005F: %globalvar += %localvar | Global Variable Name ($), Local Variable Name (@, FLOAT) | Add the value (FLOAT) stored in the Local Variable to the Global Variable|
| --------     | --------     | --------   |
| 0060: %globalvar -= %globalvar | Global Variable Name ($), Global Variable Name ($, INT) | Subtract the value (INT) stored in the Second Global Variable to the First Global Variable|
| 0061: %globalvar -= %globalvar | Global Variable Name ($), Global Variable Name ($, FLOAT) | Subtract the value (FLOAT) stored in the Second Global Variable to the First Global Variable|
| 0062: %localvar -= %localvar | Local Variable Name (@), Local Variable Name (@, INT) | Subtract the value (INT) stored in the Second Local Variable to the First Local Variable|
| 0063: %localvar -= %localvar | Local Variable Name (@), Local Variable Name (@, FLOAT) | Subtract the value (FLOAT) stored in the Second Local Variable to the First Local Variable|
| 0064: %localvar -= %globalvar | Local Variable Name (@), Global Variable Name ($, INT) | Subtract the value (INT) stored in the Global Variable to the Local Variable|
| 0065: %localvar -= %globalvar | Local Variable Name (@), Global Variable Name ($, FLOAT) | Subtract the value (FLOAT) stored in the Global Variable to the Local Variable|
| 0066: %globalvar -= %localvar | Global Variable Name ($), Local Variable Name (@, INT) | Subtract the value (INT) stored in the Local Variable to the Global Variable|
| 0067: %globalvar -= %localvar | Global Variable Name ($), Local Variable Name (@, FLOAT) | Subtract the value (FLOAT) stored in the Local Variable to the Global Variable|
| --------     | --------     | --------   |
| 0069: %globalvar *= %globalvar | Global Variable Name ($), Global Variable Name ($, FLOAT) | Multiply the value (FLOAT) stored in the Second Global Variable by the First Global Variable|
| 006A: %localvar *= %localvar | Local Variable Name (@), Local Variable Name (@, INT) | Multiply the value (INT) stored in the Second Local Variable by the First Local Variable|
| 006B: %localvar *= %localvar | Local Variable Name (@), Local Variable Name (@, FLOAT) | Multiply the value (FLOAT) stored in the Second Local Variable by the First Local Variable|
| 006D: %globalvar *= %localvar | Global Variable Name ($), Local Variable Name (@, FLOAT) | Multiply the value (FLOAT) stored in the Global Variable by the Local Variable|
| 006E: %localvar *= %globalvar | Local Variable Name (@), Global Variable Name ($, INT) | Multiply the value (INT) stored in the Local Variable by the Global Variable|
| 006F: %localvar *= %globalvar | Local Variable Name (@), Global Variable Name ($, FLOAT) | Multiply the value (FLOAT) stored in the Local Variable by the Global Variable|
| --------     | --------     | --------   |
| 0071: %globalvar /= %globalvar | Global Variable Name ($), Global Variable Name ($, FLOAT) | Divide the value (FLOAT) stored in the First Global Variable by the Second Global Variable|
| 0072: %localvar /= %localvar | Local Variable Name (@), Local Variable Name (@, INT) | Divide the value (INT) stored in the First Local Variable by the Second Local Variable|
| 0073: %localvar /= %localvar | Local Variable Name (@), Local Variable Name (@, FLOAT) | Divide the value (FLOAT) stored in the First Local Variable by the Second Local Variable|
| 0074: %globalvar /= %localvar | Global Variable Name ($), Local Variable Name (@, INT) | Divide the value (INT) stored in the Global Variable by the Local Variable|
| 0077: %localvar /= %globalvar | Local Variable Name (@), Global Variable Name ($, FLOAT) | Divide the value (FLOAT) stored in the Local Variable by the Global Variable|
| --------     | --------     | --------   |
| 0078: %globalvar += frame_delta_time * %flt | Global Variable Name ($), Float | Add the Delta Time multiplied by the float to the Global Variable|
| 0079: %localvar += frame_delta_time * %flt | Local Variable Name (@), Float | Add the Delta Time multiplied by the float to the Local Variable|
| 007A: %var += frame_delta_time * %var | Variable, Variable | Add the Delta Time multiplied by the value stored in Second Variable to the First Variable|

### Creating Variables with "Custom Values"

| Opcode      | Arguments | Description|
|:---:        |    :----:   |:---:|
| 008C: %globalvar = float_to_int %globalvar      | Global Variable Name ($), Global Variable Name ($, FLOAT)     | Convert the float stored on the second Global Variable in to an integer and store it in the first Global Variable  |
| 008D: %globalvar = int_to_float %globalvar      | Global Variable Name ($), Global Variable Name ($, INT)     | Convert the integer stored on the second Global Variable in to a float and store it in the first Global Variable  |
| 008E: %localvar = float_to_int %globalvar      | Local Variable Name (@), Global Variable Name ($, FLOAT)     | Convert the float stored on the Global Variable in to an integer and store it in the Local Variable  |
| 008F: %localvar = int_to_float %globalvar      | Local Variable Name (@), Global Variable Name ($, INT)     | Convert the integer stored on the Global Variable in to a float and store it in the Local Variable  |
| 0090: %globalvar = float_to_int %localvar      | Global Variable Name ($), Local Variable Name (@, FLOAT)     | Convert the float stored on the Local Variable in to an integer and store it in the Global Variable  |
| 0091: %globalvar = int_to_float %localvar      | Global Variable Name ($), Global Variable Name (@, INT)     | Convert the integer stored on the Local Variable in to a float and store it in the Global Variable  |
| 0092: %localvar = float_to_int %localvar      | Local Variable Name (@), Local Variable Name (@, FLOAT)     | Convert the float stored on the second Local Variable in to an integer and store it in the first Local Variable  |
| 0093: %localvar = int_to_float %localvar      | Local Variable Name (@), Local Variable Name (@, INT)     | Convert the integer stored on the second Local Variable in to a float and store it in the first Local Variable  |
| --------     | --------     | --------   |
| 0099: generate_random_int %var     | Variable    | Get a random integer and store it to a Variable  |
| 0200: sqrt %num store_to %var    | Number, Variable    | Get the Square Root of the Number and store in to the Variable  |
| 020D: generate_random_float_in_range %flt %flt store_to %var  | Float, Float, Variable   | Get a random float between the first and second Floats and store it in the Variable   |
| 020E: generate_random_int_in_range %int %int store_to %var  | Integer, Integer, Variable   | Get a random integer between the first and second Integers and store it in the Variable   |
| 042A: convert_metres_to_feet %num store_to %var | Number, Variable   | Convert the Number to feet and store it to the Variable   |
