# SIALogger Objective-C
library for simplify log and assertion

## Features

1. Five log levels:
  * Fatal
  * Error
  * Warning
  * Info
  * Trace
2. Fatal log level abort a program.
3. Assertion logs - in debug mode abort program, but in release mode only write message.
4. Log by condition (LogIf) and log with return by condition (LogRetIf)
5. Logs with file name and file line
6. Contracts requires (assertions by specific conditional)
7. Not Implemented log
8. Settings

## Using
### Settings
For changes settings get `SIALogConfig` class instance use method `sharedInstance`.
List settings:
* Max log level - Writing only if log level less the variable.
* Outputs - Classes implementation protocol `SIALogOutputProtocol` for show log messages. For example: Console, File, Crashlytics.
* Format function - Method for generating string by level, file, line, msg.

### Logs
For log use Macros `SIALog{LEVEL}(MSG, ...)`. For example:  
`SIALogTrace(@"Trace message with value:%@", value);`  
  
If you needs log by condition use Macros `SIALog{LEVEL}If(CONDITION, MSG, ...)`. For example:  
`SIALogWarningIf(nil == model, @"Model is nil");`  
  
If you needs log by condition and return from function use Macros `SIALogRet{LEVEL}If(CONDITION, RET_VALUE, MSG, ...)`. For example:  
`SIALogRetInfoIf(nil == model, nil, @"Model is nil");`

### Assertion
Assertion abort program only debug mode, but always logs.
For assert use Macros `SIALogAssertMsg(CONDITION, MSG, ...)` or `SIALogAssert(CONDITION)`. For example:  
`SIALogAssert(nil != model);`

### Contracts requires
It's not real contracts because these works only runtime. These contracts not support code analysis.
It's specifics assertion.
Macros List:
* `SIARequires(CONDITION)`
* `SIARequiresNotNil(VALUE)` For example: `SIARequiresNotNil(model)`
* `SIARequiresType(VALUE, TYPE)` For example: `SIARequiresType(model, Model)`
* `SIARequiresProtocol(VALUE, PROTOCOL)` For example: `SIARequiresProtocol(model, ModelProtocol)`
* `SIARequiresSelector(VALUE, SELECTOR)` For example: `SIARequiresSelector(model, @selector(method))`
* `SIARequiresArrayInterval(BEGIN, VALUE, END)` For example: `SIARequiresArrayInterval(0, model.value, 100)`

### Check
Check always log and abort program.
For check use method `SIALogCheck(CONDITION)` For example:  
`SIALogCheck(nil == model)`

### Not implemented
NotImplemented abort program only debug mode, but always logs.
Use macros `SIANotImplemented()`