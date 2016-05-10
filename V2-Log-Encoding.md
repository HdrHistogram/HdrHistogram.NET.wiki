
#V2 HdrHistogram Log format
The log format encodes into a single file, multiple histograms with optional shared meta data.

# File format

	([MetaData]\n)*
	[ColumnHeaders]\n
	([Histogram]\n)*

## MetaData format

	#[StartTime|BaseTime|Comment]
	
Meta data rows include comments, the StartTime and the BaseTime for the set of Histograms being logged

### StartTime value format

	[StartTime:\d*.\d{1,3}															

Start time is represented as seconds since epoch with up to 3 decimal places.
Line starts with the leading text '#[StartTime:'

	
### BaseTime value format

	[BaseTime:\d*.\d

Base time is represented as seconds since epoch with up to 3 decimal places.
Line starts with the leading text '#[BaseTime:'
	
### Comment value format

	.*

A comment is any line that leads with '#' that is not matched by the BaseTime or StartTime formats.
Comments are ignored when parsed.

## ColumnHeaders format
	StartTimestamp.*

Human readable column headers. 
Ignored when parsed.
	
## Histogram format

	[LogTimeStamp],[IntervalLengthSeconds],[MaxTime],[CompressedPayload]

### LogTimeStamp value format

	\d*.\d*
	
The `LogTimeStamp` is the start time of the Histogram in seconds since the `BaseTime` measured as a double. 
If the `BaseTime` is not provided, then this is an absolute time in seconds.

	
### IntervalLengthSeconds value format

	\d*.\d*

The interval length is the total time in seconds that the Histogram has measured.


### MaxTime value format

	\d*.\d*
	
The `MaxTime` is the finish time in seconds since the `BaseTime` measured as a double. 
This is ignored as it can be inferred from the `LogTimeStamp` and the `IntervalLengthSeconds`

### CompressedPayload format

	BASE64(
		DEFLATE(
			[Histogram]
		)
	)
		
The compressed payload is a Base64Encoded, ZLIB compressed encoding (RFC-1950) of an HdrHistogram.

The [[Encoded-Histogram-format]] is a standard format.
