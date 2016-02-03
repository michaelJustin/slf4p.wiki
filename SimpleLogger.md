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

## Output example

Log lines contain the elapsed time, log level, logger name and log message:

    176 INFO examples.Sort - Populating an array of 2 elements in reverse order.

