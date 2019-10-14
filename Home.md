Welcome to the laravel-fa wiki!


Coming features:

- varDumpToJStr($obj, $title = "", $callerOffset = 0)
Example:
`$arr = [
    "v1" => 111,
    "v2" => 222,
    "v3" => 333,
    "v4" => [
        "v5" => 555
    ]
];`
varDumpToJStr($arr);`

Log:
[2019-10-14 04:50:25] local.DEBUG: [test(TestApiController:122)]	varDumpToJStr; (type=string44), value={"v1":111,"v2":222,"v3":333,"v4":{"v5":555}}  