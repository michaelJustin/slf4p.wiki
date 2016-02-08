# Command-line configuration

[[LazLogger|http://wiki.lazarus.freepascal.org/LazLogger]] supports dynamic enabling of loggers with command-line parameters. The name of the parameter must be defined by setting the `ParamForEnabledLogGroups` parameter.

    uses LazLogger, ...
    ...
    DebugLogger.ParamForEnabledLogGroups := '--debug-enabled=';

With the LazLogger binding, all loggers are enabled by default, so you can disable them only. For example you can disable the two loggers `logger1` and `logger2` with:

    HelloWorld.exe --debug-enabled=-logger1,-logger2

LazLogger also allows to direct output to a file:

    HelloWorld.exe --debug-log=HelloWorld.log
