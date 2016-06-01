# SIALogger Swift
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
4. Log by condition (LogIf)
5. Logs with file name and file line
6. Settings

## Using
### Settings
For changes settings get `SIALogConfig` class.
List settings:
* Max log level - Writing only if log level less the variable.
* Outputs - Classes implementation protocol `SIALogOutputProtocol` for show log messages. For example: Console, File.
* Format function - Method for generating string by level, file, line, msg.

### Logs
For log use methods `SIALog.{LEVEL}(message)`. For example:  
`SIALog.Trace("Trace message with value:"+value)`  
  
If you needs log by condition use methods `SIALog.{LEVEL}If(condition, msg: message)`. For example:  
`SIALog.WarningIf(nil == model, "Model is nil")`  
  
If you needs log by condition and return from function (or other action) use methods `SIALog.{LEVEL}If(condition, msg: message) -> Bool`. For example:   
`if SIALog.InfoIf(nil == model, "Model is nil") { return }`

### Assertion
Assertion abort program only debug mode, but always logs.
For assert use methods `SIALog.Assert(condition, msg: message)` or `SIALog.Assert(condition)`. For example:  
`SIALog.Assert(nil != model)`

### Check
Check always log and abort program.
For check use method `SIALog.Check(condition)` For example:  
`SIALog.Check(nil == model)`

### NotImplemented
NotImplemented abort program only debug mode, but always logs.
Use method `SIALog.NotImplemented()`