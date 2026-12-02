# yaml

Read and write [YAML](https://yaml.org/) in [qiq](https://qiq-lang.com/): configuration files, Docker Compose and Kubernetes manifests, CI workflows, and so on. Written in qiq, with no dependencies.

```qiq
import yaml_parse_file, Node from "github.com/qiq-dev/yaml";

Node config = yaml_parse_file("config.yaml");
string host = config->get("database")->get("host")->string();
int port = config->find("database.port")->int();
```

## Install

```sh
qiq get github.com/qiq-dev/yaml
```

It needs qiq 0.8 or later.

## Into your own classes

`yaml_to_json` converts a document to JSON text. `json_decode` then builds whatever type you assign it to, and checks the document against it:

```qiq
import file_get_contents from "std/file";
import yaml_to_json from "github.com/qiq-dev/yaml";

class Database {
    public string host;
    public int port;
}

class Config {
    public string name;
    public Database database;
    public string[] tags;
}

Config config = json_decode(yaml_to_json(file_get_contents("config.yaml")));
```

```yaml
name: app
database:
  host: db.internal
  port: 5432
tags: [web, api]
```

A value of the wrong type throws `JsonException` with its path, such as `$.database.port: expected int, found a string`. Keys the class doesn't have are ignored. Properties the document doesn't mention keep the defaults the class declares, such as `public int port = 80;`.

## Reading nodes

`yaml_parse(text)` and `yaml_parse_file(path)` return the document as a `Node`. Each node is a scalar (null, a bool, an int, a float, or a string), a sequence, or a mapping, and remembers the line and column it starts at.

| Method | Gives |
| --- | --- |
| `type()` | `NodeType::Null`, `Bool`, `Int`, `Float`, `String`, `Sequence`, or `Mapping` |
| `string()`, `int()`, `double()`, `bool()` | The scalar. `string()` gives null for a null, and `double()` accepts an int too |
| `text()` | Any scalar as it's written: `0x1F`, `~`, `1.50` |
| `isNull()`, `isScalar()` | What kind of node it is |
| `get(key)`, `has(key)`, `keys()`, `entries()` | A mapping's values, in the document's order. `get` returns null for a missing key |
| `at(index)`, `items()`, `strings()` | A sequence's items. `strings()` gives them as a `string[]` |
| `size()` | How many items or entries |
| `find("a.b.0.c")` | The node at a path of keys and indexes, or null if there's none |
| `tag()` | The tag as written (`!!str`, `!Ref`), or null |
| `line()`, `column()` | Where the node starts, counting from 1 |
| `toJson()` | The node as JSON |

Reading a node as a type it doesn't have throws `YamlException`, with the node's position:

```text
line 3, column 9: expected an int, found a string
```

An empty value such as `servers:` is null. To save a check, `size()`, `items()`, `strings()`, `keys()`, `has()`, and `get()` treat a null as an empty sequence or mapping.

`yaml_parse_all(text)` reads a stream of several documents separated by `---` and returns a `Node[]`. `yaml_parse` throws if the text holds more than one document.

## Writing YAML

`yaml_encode(node)` writes a `Node` as YAML: block style, two-space indentation, and a line break at the end. Together with the methods that change a node, a program can read a configuration file, change it, and write it back:

```qiq
import file_get_contents, file_put_contents from "std/file";
import yaml_parse, yaml_encode, Node from "github.com/qiq-dev/yaml";

Node compose = yaml_parse(file_get_contents("compose.yaml"));
compose->find("services.web")->set("image", Node::fromString("nginx:1.27"));
compose->find("services.web.ports")->add(Node::fromString("443:443"));
file_put_contents("compose.yaml", yaml_encode(compose));
```

A document can also be built from scratch:

```qiq
Node config = Node::mapping()
    ->set("name", Node::fromString("app"))
    ->set("port", Node::fromInt(8080))
    ->set("hosts", Node::sequence()->add(Node::fromString("a.example"))->add(Node::fromString("b.example")));
println(yaml_encode(config));
```

```yaml
name: app
port: 8080
hosts:
  - a.example
  - b.example
```

| Function or method | Does |
| --- | --- |
| `Node::mapping()`, `Node::sequence()` | A new, empty mapping or sequence |
| `Node::fromString(s)`, `fromInt(n)`, `fromDouble(d)`, `fromBool(b)`, `Node::null()` | A new scalar |
| `set(key, node)` | Sets a mapping's key, keeping its place if it's there, or adding it at the end. Returns the mapping |
| `add(node)` | Adds an item at the end of a sequence. Returns the sequence |
| `remove(key)` | Removes a mapping's key; returns whether it was there |
| `yaml_encode(node)` | The node as YAML text |
| `yaml_encode_all(nodes)` | Several documents, separated by `---` |
| `json_to_yaml(json)` | JSON text as YAML |

To write one of your own classes, encode it as JSON first: `json_to_yaml(json_encode(config))`.

The writer keeps the document's data and its order exactly, so parsing what it writes gives the same nodes. Strings are quoted whenever they'd otherwise read as something else, under YAML 1.2 and YAML 1.1 alike, so other parsers such as PyYAML read the output the same way. That includes `"true"`, `"42"`, `"3.8"`, `"yes"`, `"on"`, and `"y"`. Text with line breaks is written as a literal block (`|`), with `|-` or `|+` when its final line breaks need it. An application's own tags, such as `!Ref`, are kept.

What doesn't survive a round trip: comments, the original layout and quoting, and anchors. An alias is written out again in full, and a merge key (`<<`) as the keys it merged.

## What it reads

It reads YAML 1.2:

- Block mappings and sequences, including a sequence at its key's own indentation (`key:` then `- item` on the next line), and flow collections (`[a, b]`, `{a: 1}`), which may span lines.
- Plain scalars that span several lines, `'single'` and `"double"` quoted strings with all the YAML escapes, and literal (`|`) and folded (`>`) block scalars with their chomping (`-`, `+`) and indentation indicators.
- Comments, `---` and `...` document markers, and `%YAML` directives.
- Anchors (`&name`) and aliases (`*name`), and merge keys (`<<: *base`, or `<<: [*a, *b]`). An alias is the same `Node` as its anchor.
- Tags: `!!str`, `!!int`, `!!float`, `!!bool`, `!!null`, `!!seq`, and `!!map` convert the value. Other tags, such as `!Ref`, keep the value as usual, and `tag()` tells you which tag it had.
- Windows line endings, and a byte order mark.

Plain scalars are typed by YAML 1.2's core schema:

| Written | Type |
| --- | --- |
| `null`, `~`, nothing | null |
| `true`, `false` (also `True`, `TRUE`, ...) | bool |
| `42`, `-7`, `0o17`, `0x1F` | int |
| `1.5`, `-.5`, `2e10`, `.inf`, `-.inf`, `.nan` | float |
| anything else | string |

In YAML 1.2, unlike 1.1, `yes`, `no`, `on`, and `off` are strings, so a GitHub workflow's `on:` key stays `"on"`. Numbers written with a leading zero (`007`) are decimal, and `12:30` is a string. An int too big for qiq's 64 bits becomes a float.

Not supported, and reported as errors: explicit keys (`? key`), and keys that are sequences or mappings. A mapping key that isn't a string, such as `1` or `true`, is kept as the text it's written with.

The parser is stricter than some, as the spec asks. A key that appears twice in a mapping is an error, and so is a tab used for indentation:

```text
line 7, column 1: duplicate key "port" (its first value is at line 3)
line 2, column 1: a tab can't be used for indentation; indent with spaces
```

## Errors

Text that isn't valid YAML throws `YamlException`. Its message gives the line and column, and for `yaml_parse_file`, the file:

```text
config.yaml: line 4, column 9: a mapping can't start on the same line as its key: put it on the next line, indented (or quote a value that holds ': ')
```

`line()`, `column()`, `file()`, and `reason()` (the message without the place) give the parts separately.

## Running the tests

```sh
qiq test
```

## License

MIT
