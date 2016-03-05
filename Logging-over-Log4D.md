# Log4D Hello World example

In the Hello World example project for the [[Log4D|http://sourceforge.net/projects/log4d/]] binding, the first lines set up and configure Log4D to use a console appender (the LogConsoleAppender unit is included in the SLF4P example folder).

    program HelloWorld;
    
    uses
      djLogOverLog4D, djLogAPI, djLoggerFactory, LogConsoleAppender,
      Log4D;
    
    var
      ConsoleAppender: ILogAppender;
      Logger: ILogger;
    
    begin
      // Log4D configuration
      ConsoleAppender := TLogConsoleAppender.Create('console');
      ConsoleAppender.Layout := TLogPatternLayout.Create(TTCCPattern);
      TLogBasicConfigurator.Configure(ConsoleAppender);
      TLogLogger.GetRootLogger.Level := Info;
      
      WriteLn('Logging with Log4D version ' + Log4DVersion);
      
      Logger := TdjLoggerFactory.GetLogger('demo');
      Logger.Info('Hello World');
      
      WriteLn('hit any key');
      ReadLn;
    end.


Output:

    Logging with Log4D version 1.2.12
    0 [2320] info demo  - Hello World
    hit any key