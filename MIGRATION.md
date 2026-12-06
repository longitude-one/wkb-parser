# Migrate WKB parsing to Spatial Decoder

Replace `Parser::parse()` with `Decoder::decode()` when your application reads
plain WKB and needs Spatial Types objects. For PostGIS EWKB inputs, review
the separate [EWKB subset] before migrating. These examples use `wkb-parser`
`3.0.1` and the `spatial-decoder` `1.0.0-RC.0` prerelease in separate Composer
projects.

Both examples read `point.wkb`, a binary file containing one WKB point at
`(1, -2)`. To create the sample file, run this command in each project
directory and save the PHP example alongside it.

```sh
php -r 'file_put_contents("point.wkb", hex2bin("0101000000000000000000f03f00000000000000c0"));'
```

## Before with wkb-parser

Install with `composer require longitude-one/wkb-parser:3.0.1` (PHP 8.1 or later).

```php
<?php

use LongitudeOne\Geo\WKB\Parser;

require __DIR__ . '/vendor/autoload.php';

$wkb = file_get_contents(__DIR__ . '/point.wkb');
if ($wkb === false) {
    throw new RuntimeException('Unable to read point.wkb.');
}

$result = (new Parser())->parse($wkb);

echo json_encode($result), PHP_EOL;
// {"type":"POINT","srid":null,"value":[1,-2],"dimension":""}
```

## After with Spatial Decoder

Use PHP 8.4 or later and install the Decoder and its Spatial Types release
candidate. Requiring Spatial Types explicitly allows Composer to select the
release candidate in a project that uses the default stable minimum.

```bash
composer require longitude-one/spatial-decoder:1.0.0-RC.0 'longitude-one/spatial-types:^1.0.0-RC.1'
```

```php
<?php

use LongitudeOne\SpatialDecoder\Decoder;
use LongitudeOne\SpatialDecoder\Strategy\WkbDecoderStrategy;

require __DIR__ . '/vendor/autoload.php';

$wkb = file_get_contents(__DIR__ . '/point.wkb');
if ($wkb === false) {
    throw new RuntimeException('Unable to read point.wkb.');
}

$decoder = new Decoder(new WkbDecoderStrategy());
$point = $decoder->decode($wkb);

echo json_encode($point->toArray()), PHP_EOL; // [1,-2]
echo $point->getSrid(), PHP_EOL;             // 0
```

Replace the `Parser` import with `Decoder` and `WkbDecoderStrategy`. Create a
`Decoder` with the WKB strategy and call `decode($wkb)` in place of `parse($wkb)`.
The result is a point object. Use `toArray()` for its coordinates and
`getSrid()` for its SRID.

Pass the bytes for one complete geometry directly to `decode()`.
Reuse the same Decoder for successive geometries, including after a failed call.

## Use the decoded object

| Legacy array key | Spatial Types API |
| --- | --- |
| `type` | `getType()` returns the geometry type enum. |
| `value` | `toArray()` gives the coordinate array. Use `getElements()` on a GeometryCollection or CompoundCurve to inspect each child object and its type. |
| `dimension` | `getDimension()` returns the layout enum, including XY for the empty legacy dimension marker. |
| `srid` | `getSrid()` returns `0` for WKB, which carries no embedded SRID. |

The default strategy builds immutable Geometry objects. Pass `['mutable' => true]`
to `WkbDecoderStrategy` when your application needs mutable objects. For Geography,
pass `['mode' => SpatialModelEnum::GEOGRAPHY]` and import
`LongitudeOne\Core\Enum\SpatialModelEnum`. Both options can be combined and apply
to the entire object graph. Selecting Geography preserves coordinate order and
values and leaves the SRID at `0`. The strategy has no `srid` option.

## Update exception handling

Replace catches for `LongitudeOne\Geo\WKB\Exception\ExceptionInterface` with
`LongitudeOne\SpatialDecoder\Exception\InvalidArgumentException` for invalid
WKB, or `DecoderExceptionInterface` from that namespace when handling decoder
failures across strategies. Match the exception type. The message and the
point at which malformed input is detected can differ from the legacy parser.

A rejected call throws without returning a partial object. Invalid headers,
truncated fields, unexpected member types, inconsistent member dimensions and
trailing bytes are examples of structural failures. A decoded object can still
fail geometric validation. Strategy option errors are Symfony OptionsResolver
exceptions raised during construction, such as when `mode` is a string or
`mutable` is an integer.

## Check historical compatibility

The [historical compatibility inventory] covers the test suite from wkb-parser
commit `86bfca8`, the source of release `3.0.1`.

| Historical cases | WKB migration behavior |
| --- | --- |
| 40 compatible binary fixtures | Preserve byte order handling, geometry types, coordinate values, member order, dimensions and empty values. Arrays become spatial objects, absent SRID becomes `0`, and coordinate comparisons use binary doubles. |
| 134 EWKB binary fixtures | Rejected by the WKB strategy because the bytes use PostGIS Z, M or SRID flags. Classification follows the encoded flags. For example, `ndrPointValueWithSrid` actually contains plain XY WKB and still decodes. |
| 8 other binary fixtures for CurvePolygon, MultiCurve and MultiSurface | Rejected because these types are outside the WKB strategy's supported set. |
| Five hex text forms for each of the 182 successful legacy fixtures | Rejected as direct inputs. Convert the transport text to bytes before selecting the strategy that matches the representation. |
| 15 malformed binary fixtures exercised through both legacy invocation styles | Still rejected. The decoder uses its own exception class and diagnostics. An unsupported root can be rejected before an invalid member is reached. |
| Parser constant identities and standalone Reader tests, including reader reuse | Excluded. Constant identities belong to the legacy API, and byte fragments, cursor operations and reader reloads do not represent complete geometries. Decoder reuse is covered separately. |

PostGIS EWKB and MySQL's SRID-prefixed internal binary format are outside the
WKB strategy. Spatial Decoder provides separate strategies for the documented
[EWKB subset] and [MySQL profile]. Check their limits for your input. The WKB
compatibility inventory contains no MySQL wrapper fixtures and does not establish
EWKB compatibility with the separate strategy.

The Spatial Docs development site provides a runnable example in the
[WKB usage guide] and the type and dimension matrix, byte order and empty
values in the [WKB reference].

[historical compatibility inventory]: https://github.com/longitude-one/spatial-decoder/blob/1.0.0-RC.0/tests/Legacy/WkbParser/README.md
[EWKB subset]: https://github.com/longitude-one/spatial-decoder/blob/1.0.0-RC.0/docs/decoding.md#ewkb-decoding
[MySQL profile]: https://github.com/longitude-one/spatial-decoder/blob/1.0.0-RC.0/docs/decoding.md#mysql-spatial-columns
[WKB usage guide]: https://longitude-one.github.io/spatial-docs/spatial-decoder/v1/wkb-decoding.html#decode-a-point
[WKB reference]: https://longitude-one.github.io/spatial-docs/spatial-decoder/v1/wkb-decoding.html#supported-types-and-coordinate-layouts
