# SIALogger Objective-C
library for simplify log and assertion

## Contents
1. Config
2. Logs
3. Assertion
4. Check
4. Contracts requires
5. Not implemented
6. Log format
7. Colorful

## Description
### Config
For changes settings get `SIALogConfig` class.  
List settings:
* Max log level - Writing only if log level less the variable.
* Outputs - Classes implementation protocol `SIALogOutputProtocol` for show log messages. For example: Console, File.
* Format time - String by generate current time. for more information see: [NSDateFormatter](http://www.unicode.org/reports/tr35/tr35-31/tr35-dates.html#Date_Format_Patterns)

### Logs
Supported five log level:
  * Fatal
  * Error
  * Warning
  * Info
  * Trace

Fatal log always abort a program.  

For log use Macros `SIALog{LEVEL}(MSG, ...)`. For example:  
`SIALogTrace(@"Trace message with value:%@", value);`  
  
If you needs log by condition use Macros `SIALog{LEVEL}If(CONDITION, MSG, ...)`. For example:  
`SIALogWarningIf(nil == model, @"Model is nil");`  
  
If you needs log by condition and return from function (or other action) use Macros `SIALog{LEVEL}If(CONDITION, MSG, ...)`. For example: ` if (SIALogInfoIf(nil == model, @"Model is nil")) { return; }`

### Assertion
Assertion abort program only debug mode, but always logs.
For assert use Macros `SIALogAssertMsg(CONDITION, MSG, ...)` or `SIALogAssert(CONDITION)`. For example:  
`SIALogAssert(nil != model);`

### Check
Check always log and abort program.
For check use method `SIALogCheck(CONDITION)` For example:  
`SIALogCheck(nil == model)`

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

### Not implemented
NotImplemented abort program only debug mode, but always logs.
Use macros `SIANotImplemented()`