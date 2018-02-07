<div id="short-nav">

<dl>

<dd>`import "./Geodetic"`</dd>

</dl>

<dl>

<dd>[Overview](#pkg-overview)</dd>

<dd>[Index](#pkg-index)</dd>

</dl>

</div>

<div id="pkg-overview" class="toggleVisible">

<div class="collapsed">

## Overview ▹

</div>

<div class="expanded">

## Overview ▾

TMS Global Geodetic Profile ---------------------------

Functions necessary for generation of global tiles in Plate Carre projection, EPSG:4326, "unprojected profile".

Such tiles are compatible with Google Earth (as any other EPSG:4326 rasters) and you can overlay the tiles on top of OpenLayers base map.

Pixel and tile coordinates are in TMS notation (origin [0,0] in bottom-left).

What coordinate conversions do we need for TMS Global Geodetic tiles?

Global Geodetic tiles are using geodetic coordinates (latitude,longitude) directly as planar coordinates XY (it is also called Unprojected or Plate Carre). We need only scaling to pixel pyramid and cutting to tiles. Pyramid has on top level two tiles, so it is not square but rectangle. Area [-180,-90,180,90] is scaled to 512x256 pixels. TMS has coordinate origin (for pixels and tiles) in bottom-left corner. Rasters are in EPSG:4326 and therefore are compatible with Google Earth.

LatLon <-> Pixels <-> Tiles

WGS84 coordinates Pixels in pyramid Tiles in pyramid lat/lon XY pixels Z zoom XYZ from TMS EPSG:4326

<pre>  .----.                ----
/       \     <->    /--------/    <->      TMS
\      /         /--------------/
  -----        /--------------------/
</pre>

WMS, KML Web Clients, Google Earth TileMapService

</div>

</div>

<div id="pkg-index" class="toggleVisible">

<div class="collapsed">

## Index ▹

</div>

<div class="expanded">

## Index ▾

<div id="manual-nav">

<dl>

<dd>[type GlobalGeodetic](#GlobalGeodetic)</dd>

<dd>    [func NewGlobalGeodetic(tileSize int64) *GlobalGeodetic](#NewGlobalGeodetic)</dd>

<dd>    [func (this *GlobalGeodetic) LatLonToPixels(lat float64, lon float64, zoom int64) (float64, float64)](#GlobalGeodetic.LatLonToPixels)</dd>

<dd>    [func (this *GlobalGeodetic) PixelsToTile(px float64, py float64) (int64, int64)](#GlobalGeodetic.PixelsToTile)</dd>

<dd>    [func (this *GlobalGeodetic) Resolution(zoom int64) float64](#GlobalGeodetic.Resolution)</dd>

<dd>    [func (this *GlobalGeodetic) TileBounds(tx float64, ty float64, zoom int64) (float64, float64, float64, float64)](#GlobalGeodetic.TileBounds)</dd>

</dl>

</div>

#### Package files

<span style="font-size:90%">[GlobalGeodetic.go](/src/target/GlobalGeodetic.go)</span>

</div>

</div>

<div id="pkg-callgraph" class="toggle" style="display: none">

<div class="collapsed">

## Internal call graph ▹

</div>

<div class="expanded">

## Internal call graph ▾

In the call graph viewer below, each node is a function belonging to this package and its children are the functions it calls—perhaps dynamically.

The root nodes are the entry points of the package: functions that may be called from outside the package. There may be non-exported or anonymous functions among them if they are called dynamically from another package.

Click a node to visit that function's source code. From there you can visit its callers by clicking its declaring `func` token.

Functions may be omitted if they were determined to be unreachable in the particular programs or tests that were analyzed.

</div>

</div>

## type [GlobalGeodetic](/src/target/GlobalGeodetic.go?s=1355:1403#L28) [¶](#GlobalGeodetic)

<pre>type GlobalGeodetic struct {
    <span class="comment">// contains filtered or unexported fields</span>
}</pre>

### func [NewGlobalGeodetic](/src/target/GlobalGeodetic.go?s=1405:1459#L32) [¶](#NewGlobalGeodetic)

<pre>func NewGlobalGeodetic(tileSize [int64](/pkg/builtin/#int64)) *[GlobalGeodetic](#GlobalGeodetic)</pre>

### func (*GlobalGeodetic) [LatLonToPixels](/src/target/GlobalGeodetic.go?s=1603:1704#L39) [¶](#GlobalGeodetic.LatLonToPixels)

<pre>func (this *[GlobalGeodetic](#GlobalGeodetic)) LatLonToPixels(lat [float64](/pkg/builtin/#float64), lon [float64](/pkg/builtin/#float64), zoom [int64](/pkg/builtin/#int64)) ([float64](/pkg/builtin/#float64), [float64](/pkg/builtin/#float64))</pre>

Converts lat/lon to pixel coordinates in given zoom of the EPSG:4326 pyramid

### func (*GlobalGeodetic) [PixelsToTile](/src/target/GlobalGeodetic.go?s=1896:1975#L49) [¶](#GlobalGeodetic.PixelsToTile)

<pre>func (this *[GlobalGeodetic](#GlobalGeodetic)) PixelsToTile(px [float64](/pkg/builtin/#float64), py [float64](/pkg/builtin/#float64)) ([int64](/pkg/builtin/#int64), [int64](/pkg/builtin/#int64))</pre>

Returns coordinates of the tile covering region in pixel coordinates

### func (*GlobalGeodetic) [Resolution](/src/target/GlobalGeodetic.go?s=2088:2146#L55) [¶](#GlobalGeodetic.Resolution)

<pre>func (this *[GlobalGeodetic](#GlobalGeodetic)) Resolution(zoom [int64](/pkg/builtin/#int64)) [float64](/pkg/builtin/#float64)</pre>

### func (*GlobalGeodetic) [TileBounds](/src/target/GlobalGeodetic.go?s=2236:2347#L60) [¶](#GlobalGeodetic.TileBounds)

<pre>func (this *[GlobalGeodetic](#GlobalGeodetic)) TileBounds(tx [float64](/pkg/builtin/#float64), ty [float64](/pkg/builtin/#float64), zoom [int64](/pkg/builtin/#int64)) ([float64](/pkg/builtin/#float64), [float64](/pkg/builtin/#float64), [float64](/pkg/builtin/#float64), [float64](/pkg/builtin/#float64))</pre>

Returns bounds of the given tile
