#Why
Dates are parsed and unparsed as strings due to the original plan of using AWS Relational Databases which would not have supported DateTimes. 

#Format
Dates are formatted as follows,
```
Year.Month.Day.Hour.Minute.Second
```

An example of this might be,
```
16.11.12.1.30.0
```
Which would yield the following information,
```
Year: 16
Month: 11
Day: 12
Hour: 1
Minute: 30
Seconds: 0
```

#Usage
Parsers are made in both the backend and front end to successfully create *DateTime* value types.
##Backend
In the backend the _Parser_ class is used to parse and unparse dates. Parser is written in the following namespace,
```
ProtestBackend.DLL
```

Example usage is,
```
ProtestBackend.DLL.Parser.UnparseDate(DateTime);
```
```
ProtestBackend.DLL.Parser.ParseDate(string);
```

##Frontend
In the frontend the _DataParser_ class is used to parse and unparse dates.

Example usage is,
```
DataParser.UnparseDate(DateTime);
```
```
DataParser.ParseDate(string);
```