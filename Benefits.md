### For new projects

New open source projects can start using a SimpleLogger or NOPLogger and later chose the binding for the preferred logging framework. You can even chose to roll your own binding for existing frameworks. And you can chose the final logging framework which best matched licensing requirements, to be compatible with other (free open source or commercial licenses) used in your projects.

### For projects which use SLF4P

#### Add detailed console logging to DUnit and FPCUnit test projects

With a SimpleLogger, test projects can write helpful information during test runs. No log framework configuration is required, just add the djLogOverSimpleLogger unit to your project and define {$APPTYPE CONSOLE}.