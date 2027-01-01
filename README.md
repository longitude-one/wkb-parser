# longitude-one/wkb-parser

![longitude-one/wkb-parser](https://img.shields.io/badge/longitude--one-wkb--parser-blue)
![Stable release](https://img.shields.io/github/v/release/longitude-one/wkb-parser)
[![Packagist License](https://img.shields.io/packagist/l/longitude-one/wkb-parser)](https://github.com/longitude-one/wkb-parser/blob/main/LICENSE)

Parser library for 2D, 3D, and 4D Open Geospatial Consortium (OGC) WKB or PostGIS EWKB spatial object data.

[![PHP CI](https://github.com/longitude-one/wkb-parser/actions/workflows/ci.yml/badge.svg)](https://github.com/longitude-one/wkb-parser/actions/workflows/ci.yml)
[![Maintainability](https://api.codeclimate.com/v1/badges/ffeaf1d4951397904a33/maintainability)](https://codeclimate.com/github/longitude-one/wkb-parser/maintainability)
[![Test Coverage](https://api.codeclimate.com/v1/badges/ffeaf1d4951397904a33/test_coverage)](https://codeclimate.com/github/longitude-one/wkb-parser/test_coverage)
![Minimum PHP Version](https://img.shields.io/packagist/php-v/longitude-one/wkb-parser.svg?maxAge=3600)


[![CI](https://github.com/longitude-one/wkb-parser/actions/workflows/ci.yml/badge.svg)](https://github.com/longitude-one/wkb-parser/actions/workflows/ci.yml)
[![Downloads](https://img.shields.io/packagist/dm/longitude-one/wkb-parser.svg)](https://packagist.org/packages/longitude-one/wkb-parser)

> [!NOTE]
> This package is the continuation of the now abandoned [creof/wkt-parser](https://github.com/creof/wkb-parser) package.

## Installation

```bash
composer require longitude-one/wkb-parser
```

## Support schedule for WKB Parser 3.x

The end dates in this schedule are inclusive.

3.x receives security fixes only in 2027. Support for 2.x ended on 31 December 2025.

| Period | Maintenance |
| --- | --- |
| Through December 31, 2026 | Feature updates and non-security bug fixes |
| January 1 through December 31, 2027 | Security fixes only |
| From January 1, 2028 | End of support |

See the [WKB Parser roadmap](https://www.longitude-one.fr/wkb-parser/index.html).
Repository archival is a separate decision based on replacement availability
and any remaining migration gaps.

## Migrate to Spatial Decoder

Use [Spatial Decoder 1.0.0] or a later 1.x release for new WKB and EWKB integrations.
Start with the [WKB migration guide](MIGRATION.md) for PHP requirements, examples
and guidance for EWKB inputs. See the [Spatial Decoder WKB Epic]
for implementation and compatibility details.

[Spatial Decoder 1.0.0]: https://github.com/longitude-one/spatial-decoder/releases/tag/1.0.0
[Spatial Decoder WKB Epic]: https://github.com/longitude-one/spatial-decoder/issues/5

## Usage

There are two use patterns for the parser. The value to be parsed can be passed into the constructor, then parse()
called on the returned ```Parser``` object:

```php
$parser = new Parser($input);

$value = $parser->parse();
```

If many values need to be parsed, a single ```Parser``` instance can be used:

```php
$parser = new Parser();

$value1 = $parser->parse($input1);
$value2 = $parser->parse($input2);
```

### Input value

#### Encoding

The parser currently supports 3 WKB encodings:

 - OGC v1.1
 - OGC v1.2
 - PostGIS EWKB

#### Format

The parser supports a number of input formats:

 - Binary string (as returned from database or ```pack('H*', $hexString)```)
 - Bare hexadecimal text string (```'01010000003D0AD7A3.....'```)
 - Hexadecimal test string prepended with ```x```, ```X```, ```0x```, or ```0X``` (```'0x01010000003D0AD7A3.....'```, etc.)

## Return

The parser will return an array with the keys ```type```, ```value```, ```srid```, and ```dimension```.
- ```type``` string, the uppercase spatial object type (```POINT```, ```LINESTRING```, etc.) without any dimension.
- ```value``` array, contains integer or float values for points, nested arrays containing these based on spatial object type, or empty array for EMPTY geometry.
- ```srid``` integer, the SRID if present in EWKB value, ```null``` otherwise.
- ```dimension``` string, will contain ```Z```, ```M```, or ```ZM``` for the respective 3D and 4D objects, ```null``` otherwise.

## Exceptions

The ```Reader``` and ```Parser``` will throw exceptions implementing interface ```CrEOF\Geo\WKB\Exception\ExceptionInterface```.

## References
 - PostGIS EWKB - https://github.com/postgis/postgis/blob/master/doc/ZMSgeoms.txt
 - OGC Simple Feature Access, Part 1 - http://www.opengeospatial.org/standards/sfa
 - OGC Simple Feature Access, Part 2 - http://www.opengeospatial.org/standards/sfs

