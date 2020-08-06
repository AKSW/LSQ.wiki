Probing attempts to automatically detect the format of an input log in order to recognize the semantics of the contained records.
By default, up to the first 1000 lines of a log file are parsed against all known log formats. The format for which the highest score could be obtained wins. The score is the average number of extracted RDF properties per recognized record.



## Example Uses
```
lsq probe file.log
lsq probe *.log
```

LSQ's database of default known log formats is stored in the file [default-log-formats.ttl](https://github.com/AKSW/LSQ/blob/master/lsq-parser/src/main/resources/default-log-formats.ttl).
The patterns are processed by the [lsq-parser](https://github.com/AKSW/LSQ/blob/master/lsq-parser/) module which implements a subset of Apache's(mod_log_config options)[http://httpd.apache.org/docs/current/mod/mod_log_config.html].
