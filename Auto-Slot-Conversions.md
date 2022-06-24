## Auto slot conversions

When slots of different Types are connected, the following happens:
- n means the conversion is nonsensical (like turning a date into a file) or not supported yet so it returns an empty value.

| to Slot > <br>v from Slot |File |Text   |Bool   |Int    |Float   |Date   |List| Image |
|-|-|-|-|-|-|-|-|-|
|File|-|filepath as Text|true if File exists|1 if File exists else 0|1 if File exists else 0|n|n| n|
|Text|file at path|-|true if Text not empty|trying to parse to int|trying to parse to float|n|List with 1 Element of given value|n |
|Bool|n|false → "false" |-|false -> 0, true -> 1|false -> 0.0, true -> 1.0|n|List with 1 Element of given value|n |
|Int|n|125  -> "125"|true if > 0|-|1 -> 1.0|n|List with 1 Element of given value|n |
|Float|n|3.2031 -> "3.20"|true if >= 1|rounded int (0.4->0)<br>(0.6->1)|-|n|List with 1 Element of given value| n|
|Date|n|30.|a|a|a|-|n| n|
|List|n|List -> "[val1, val2...]"|true if List is not empty|List Count|List Count|n|-|n|
|Image|n|n|n|n|n|n|n|-|
