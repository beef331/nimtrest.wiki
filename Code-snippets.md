# 24 bit integers
A simple way of doing 24 bit integers.

```nim
import std/strutils
type int24 {.packed.} = object
  data {.bitsize: 24.}: int32

proc `+`*(a, b: int24): int24 = int24(data: a.data + b.data)
proc `-`*(a, b: int24): int24 = int24(data: a.data - b.data)
proc `div`*(a, b: int24): int24 = int24(data: a.data div b.data)
proc `*`*(a, b: int24): int24 = int24(data: a.data * b.data)
proc `>`*(a, b: int24): bool = a.data > b.data


proc `$`(i: int24): string = $i.data

proc low(_: typedesc[int24]): int = -8388608
proc high(_: typedesc[int24]): int = 8388607

proc toInt24(i: SomeNumber): int24 =
  let u32 = int32(i)
  if u32 notin int32(int24.low)..int32(int24.high):
    raise (ref RangeDefect)(msg: $u32 & " not in int24 range.")
  int24(data: u32)

proc `'i24`(s: static string): int24 =
  when parseInt(s) notin int24.low .. int24.high:
    {.error: $i & " not in int24 range.".}
  int24(data: int32 parseInt(s))


var a = 300'i24
assert sizeof(a) == 3
echo a + 3'i24
```

# Force alignment to a size
```nim
import std/macros

macro offsetOfDot(t: typed): untyped = newLit t[^1].getOffset

proc isAligned(t: typedesc[object]): bool =
  for x in t().fields:
    when x.offsetOfDot() mod 64 != 0:
      return false
  true
type Aligned64 = concept type A
  A is object
  isAligned(A)


proc doThing(a: Aligned64) = 
  echo a


type MyType = object
  a: int
  b{.align: 64.}: int

doThing(MyType())
```
