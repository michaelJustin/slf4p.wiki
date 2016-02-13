Simple implementation of Logger that sends all enabled log messages to the console. 

## SimpleLogger registration

    program Test;
    interface
    uses
      djLogOverSimpleLogger, // registers the 'simple' logger implementation
      UnitA, ...
      ...;
    begin
      ...
    end.

## SimpleLogger configuration

### Default log level for new loggers

`defaultLogLevel` - sets the default log level of the logger factory.


    // set default log level any time
    SimpleLogger.Configure('defaultLogLevel', 'info');
    ...
    Logger := LoggerFactory.GetLogger('examples.Sort');
    ...
    Logger.Info('Populating an array of 2 elements in reverse order.');


### Output example

Log lines contain the elapsed time, log level, logger name and log message:

    176 INFO examples.Sort - Populating an array of 2 elements in reverse order.

## Date and time format

`showDateTime` - Set to true if you want the current date and time to be included in output messages. Default is false

`dateTimeFormat` - The date and time format to be used in the output messages. The pattern describing the date and time format is defined by FormatDateTime. If the format is not specified or is invalid, the number of milliseconds since start up will be output. 