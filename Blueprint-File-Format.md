# The Blueprint File Format (.bff)

This section describes the file format used for storing project data in detail. Every table contains the name, size and
type of each field. Primitives like integers are stored in little endian format, their size can be read from the size
column.

## Primitives

### UUID

Every UUID consists of two 8-byte integers, for the least and most significant parts. Most significant first, least
second.

| name    | type    | size (in byte) | description            |
|---------|---------|----------------|------------------------|
| ms bits | integer | 8              | most-significant bits  |
| ls bits | integer | 8              | least-significant bits |

### Array

Arrays are stored as an integer denoting its number of elements followed by the elements themselves.

| name    | type    | size (in byte) | description        |
|---------|---------|----------------|--------------------|
| count   | integer | 4              | number of elements |
| entry 0 |         |                | first element      |
| entry 1 |         |                | second element     |
| ...     |         |                |                    |
| entry N |         |                | last element       |

### String

A string works just like an array of bytes, containing the characters encoded in the machines character set.

## Context

| name       | type            | size (in byte) | description            |
|------------|-----------------|----------------|------------------------|
| registry   | registry        |                | function registry      |
| blueprints | blueprint array |                | list of all blueprints |

## Registry

| name      | type           | size (in byte) | description           |
|-----------|----------------|----------------|-----------------------|
| functions | function array |                | list of all functions |

## Function

### Not / And

| name             | type    | size (in byte) | description        |
|------------------|---------|----------------|--------------------|
| type id = (0, 1) | integer | 1              | function type      |
| uuid             | uuid    |                | function unique id |

### Others

| name         | type              | size (in byte) | description          |
|--------------|-------------------|----------------|----------------------|
| type id = 2  | integer           | 1              | function type        |
| uuid         | uuid              |                | function unique id   |
| inputs       | uuid array        |                | list of input pins   |
| outputs      | uuid array        |                | list of output pins  |
| instructions | instruction array |                | list of instructions |

## Instruction

| name    | type    | size (in byte) | description           |
|---------|---------|----------------|-----------------------|
| type id | integer | 1              | instruction type      |
| uuid    | uuid    |                | instruction unique id |

### Get Attribute

| name        | type    | size (in byte) | description           |
|-------------|---------|----------------|-----------------------|
| type id = 1 | integer | 1              | instruction type      |
| uuid        | uuid    |                | instruction unique id |
| attribute   | uuid    |                | attribute to get      |

### Set Attribute

| name        | type    | size (in byte) | description           |
|-------------|---------|----------------|-----------------------|
| type id = 2 | integer | 1              | instruction type      |
| uuid        | uuid    |                | instruction unique id |
| attribute   | uuid    |                | attribute to set      |
| value       | uuid    |                | value to get          |

### Get Register

| name        | type    | size (in byte) | description           |
|-------------|---------|----------------|-----------------------|
| type id = 3 | integer | 1              | instruction type      |
| uuid        | uuid    |                | instruction unique id |
| register    | uuid    |                | register to get       |
| index       | integer | 4              | index to get at       |

### Set Register

| name        | type    | size (in byte) | description           |
|-------------|---------|----------------|-----------------------|
| type id = 4 | integer | 1              | instruction type      |
| uuid        | uuid    |                | instruction unique id |
| register    | uuid    |                | register to set       |
| index       | integer | 4              | index to set at       |
| value       | uuid    |                | value to get          |

### Call

| name        | type       | size (in byte) | description           |
|-------------|------------|----------------|-----------------------|
| type id = 5 | integer    | 1              | instruction type      |
| uuid        | uuid       |                | instruction unique id |
| callee      | uuid       |                | function callee       |
| args        | uuid array |                | list of argument      |

### Get Result

| name        | type    | size (in byte) | description                        |
|-------------|---------|----------------|------------------------------------|
| type id = 6 | integer | 1              | instruction type                   |
| uuid        | uuid    |                | instruction unique id              |
| call        | uuid    |                | call instruction to get result for |
| index       | integer | 4              | index to get at                    |

### Constant

| name        | type    | size (in byte) | description           |
|-------------|---------|----------------|-----------------------|
| type id = 7 | integer | 1              | instruction type      |
| uuid        | uuid    |                | instruction unique id |
| value       | boolean | 1              | constant value        |

## Blueprint

| name       | type         | size (in byte) | description              |
|------------|--------------|----------------|--------------------------|
| uuid       | uuid         |                | blueprint unique id      |
| label      | string       |                | node label               |
| base color | integer      | 4              | node base color          |
| inputs     | string array |                | list of input pin names  |
| outputs    | string array |                | list of output pin names |
| function   | uuid         |                | underlying function      |
