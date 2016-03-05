### For new projects

New projects can start with the provided SimpleLogger or NOPLogger implementations, and choose the actual binding for the preferred logging framework later.

If your application is ready to be released, you can choose a logging framework which best matches the licensing requirements, for example to be compatible with other libraries used in your projects. 

You can also bind different logging frameworks for different distributions of your product. 

Also, if you distribute your projects with source code, your end users can choose the logging framework.

### For projects which use SLF4P

#### Add detailed console logging to DUnit and FPCUnit test projects

With a SimpleLogger, test projects can write helpful information during test runs. No log framework configuration is required, just add the djLogOverSimpleLogger unit to your project and define {$APPTYPE CONSOLE}.