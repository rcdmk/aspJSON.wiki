## Dates and times

1. Dates and times are all assumed as UTC values and no indication of timezone offset is added to the output.
2. There is no way, currently, for this tool to detect when a string is a date or time value and thus all values are parsed as regular strings.

## Multidimensional arrays

This tool currently only supports up to bidimensional arrays. Multidimensional arrays with more than 2 dimensions are not supported and will cause the parsing to fail.

## Timezones

This tool uses the server timezone offset for date and time values. There is a plan to remove this "feature" in the next releases and assume all dates and times as UTC values.