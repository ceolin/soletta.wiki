## libsoletta and tools
Dependency | version | optional | comment
-----------|---------|----------|--------
chrpath    |         | yes      | If building without chrpath the user is supposed to adjust LD_LIBRARY_PATH or so to be able to run soletta binaries from build directory
gcc        |>= 4.7   | no       |
python     |>= 3.4   | no       |
python-jsonschema | | no        |


## Node types dependencies
Dependency | version | optional | comment
-----------|---------|----------|---------
libudev    |>=204    | yes      |Depends on API available since libudev 183 (but 183 was not tested yet).

### String
Dependency | version | optional | comment
-----------|---------|----------|---------
[ICU](http://site.icu-project.org/)|>= 52.1| yes |
[libpcre](http://www.pcre.org/)|>= 8.12| yes |