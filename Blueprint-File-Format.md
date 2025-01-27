# The Blueprint File Format (.bff)

This section describes the file format used for storing project data in detail. Every table contains the name, size and
type of each field. Primitives like integers are stored in little endian format, their size can be read from the size
column.

## Primitives

### UUID

Every UUID consists of two 8-byte integers, for the least and most significant parts. Most significant first, least
second.

| name    | type    | size (in byte) | description |
|---------|---------|----------------|-------------|
| ms bits | integer | 8              |             |
| ls bits | integer | 8              |             |

### Array

Arrays are stored as an integer denoting its number of elements followed by the elements themselves.

| name    | type    | size (in byte) |
|---------|---------|----------------|
| count   | integer | 4              |
| entry 0 |         |                |
| entry 1 |         |                |
| ...     |         |                |
| entry N |         |                |

### String

A string works just like an array of bytes, containing the characters encoded in the machines character set.

## Context

| name       | type            | size (in byte) |
|------------|-----------------|----------------|
| registry   | registry        |                |
| blueprints | blueprint array |                |

## Registry

| name      | type           | size (in byte) |
|-----------|----------------|----------------|
| functions | function array |                |

## Function

### Not / And

| name             | type    | size (in byte) |
|------------------|---------|----------------|
| type id = (0, 1) | integer | 1              |
| uuid             | uuid    |                |

### Others

| name         | type              | size (in byte) |
|--------------|-------------------|----------------|
| type id = 2  | integer           | 1              |
| uuid         | uuid              |                |
| inputs       | uuid array        |                |
| outputs      | uuid array        |                |
| instructions | instruction array |                |

## Instruction

| name    | type    | size (in byte) |
|---------|---------|----------------|
| type id | integer | 1              |
| uuid    | uuid    |                |

### Get Attribute

| name        | type    | size (in byte) |
|-------------|---------|----------------|
| type id = 1 | integer | 1              |
| uuid        | uuid    |                |
| attribute   | uuid    |                |

### Set Attribute

| name        | type    | size (in byte) |
|-------------|---------|----------------|
| type id = 2 | integer | 1              |
| uuid        | uuid    |                |
| attribute   | uuid    |                |
| value       | uuid    |                |

### Get Register

| name        | type    | size (in byte) |
|-------------|---------|----------------|
| type id = 3 | integer | 1              |
| uuid        | uuid    |                |
| register    | uuid    |                |
| index       | integer | 4              |

### Set Register

| name        | type    | size (in byte) |
|-------------|---------|----------------|
| type id = 4 | integer | 1              |
| uuid        | uuid    |                |
| register    | uuid    |                |
| index       | integer | 4              |
| value       | uuid    |                |

### Call

| name        | type       | size (in byte) |
|-------------|------------|----------------|
| type id = 5 | integer    | 1              |
| uuid        | uuid       |                |
| callee      | uuid       |                |
| args        | uuid array |                |

### Get Result

| name        | type    | size (in byte) |
|-------------|---------|----------------|
| type id = 6 | integer | 1              |
| uuid        | uuid    |                |
| call        | uuid    |                |
| index       | integer | 4              |

### Constant

| name        | type    | size (in byte) |
|-------------|---------|----------------|
| type id = 7 | integer | 1              |
| uuid        | uuid    |                |
| value       | boolean | 1              |

## Blueprint

| name       | type         | size (in byte) |
|------------|--------------|----------------|
| uuid       | uuid         |                |
| label      | string       |                |
| base color | integer      | 4              |
| inputs     | string array |                |
| outputs    | string array |                |
| function   | uuid         |                |
