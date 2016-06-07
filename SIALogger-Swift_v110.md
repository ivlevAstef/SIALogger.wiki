# SIALogger Objective-C
library for simplify log and assertion

## Contents
1. Config
2. Logs
3. Assertion
4. Check
5. Not implemented
6. Log format
7. Extensions
8. Colorful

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

### Not implemented
NotImplemented abort program only debug mode, but always logs.
Use method `SIALog.NotImplemented()`

### Log format
Supported seven tokens:
* `%t` - log time. see more: Config/Format time.
* `%L` - log level, with normal name. For example: 'Fatal', 'Error', 'Warning', 'Info', 'Trace'.
* `%3` - log level, with short name. For example: 'FTL', 'ERR', 'WRN', 'INF', 'TRC'.
* `%U` - log level, with upper case normal name. For example: 'FATAL', 'ERROR', 'WARNING', 'INFO', 'TRACE'.
* `%f` - log file.
* `%l` - log line.
* `%m` - log message.

Log format supported into `SIALogConsoleOutput` and `SIALogDocumentsFileOutput`. Your can init there classes with format string. For example:  
`SIALogConsoleOutput(logFormat: "%t [%U] {%f:%l}: %m")`

Also your can using SIALogFormatter class. For example:  
```
let msg: SIALogMessage = ...
let formatter = SIALogFormatter(format: "%t [%L] {%f:%l}: %m") 
let fullLogText : String = formatter.toString(msg)
```
### Extensions
Your can wrote SIALogOutputProtocol implementation. For example, your want to wrote logs into BD. Your can wrote:
```
class YourLogBDOutput : SIALogOutputProtocol {
  func log(msg: SIALogMessage) {
    writeToBD(...)
  }
}

...
//initialized code
SIALogConfig.outputs = [ YourLogBDOutput() ]
```

###Colorful
Your can plug color module. See more Install paragraph: [Colorful](https://github.com/ivlevAstef/SIALogger/blame/master/README.md#L26-L29)

For usage your must rewrite outputs on `SIALogColoredConsoleOutput`. For example:
```
SIALogConfig.outputs = [ SIALogColoredConsoleOutput() ]
```
The output supported log format (see above), but contains additional token: `%c`. This token beginning/ending paint text, use colors for current message level. For example:
```
SIALogConfig.outputs = SIALogColoredConsoleOutput(logFormat: "%t %c[%3]%c {%f:%l}: %m")

SIALog.Trace("message 1")
SIALog.Info("message 2")
SIALog.Warning("message 3")
SIALog.Error("message 4")
SIALog.Fatal("message 5")
```

And your can see similar log:  
![Log View](https://cloud.githubusercontent.com/assets/5517599/15848089/800436b6-2cac-11e6-8144-e137a9db9ab2.png)  

As well your can change level color. For example:
```
let output = SIALogColoredConsoleOutput(logFormat: "%t %c[%U] {%f:%l}:%c %m")

output.setForegroundColor(SIALogColor(255, 0, 0), level:SIALogLevel.Error)
output.setBackgroundColor(SIALogColor(0, 255, 0), level:SIALogLevel.Error)

SIALogConfig.outputs = [output]
```