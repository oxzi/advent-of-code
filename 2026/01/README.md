# 2026, Day 01

Solution for [day 1](https://adventofcode.com/2026/day/1) in [Icinga 2 DSL](https://icinga.com/docs/icinga-2/latest/doc/17-language-reference/).

First, transpile the input file (either `input` or `input_demo`) to a single Icinga 2 configuration file, holding its value as an array.

```
$ # Transpile demo input
$ awk 'BEGIN { print "input = [" } { print $0 "," } END { print "]" }' input_demo > input.conf

$ # Transpile real input
$ awk 'BEGIN { print "input = [" } { print $0 "," } END { print "]" }' input > input.conf
```

This `input.conf` file is then being [included](https://icinga.com/docs/icinga-2/latest/doc/17-language-reference/#includes) in the main file.

From there, Icinga 2 can be used like a functional programming language, easing today's puzzle.

```
$ # Based on input_demo

$ icinga2 console -r ./day01.conf
information/config: Part One: 186276
information/config: Part Two: 193050
null
```

For development, the Icinga 2 container image can be used.

```
$ podman run -t -it --rm -v $(pwd):/app icinga/icinga2:2.16.6 bash
```
