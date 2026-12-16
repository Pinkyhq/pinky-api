# math

A library of math functions.

## Functions

| Signature | Description | Notes |
| --- | --- | --- |
| `number math.abs(x)` | Returns the absolute value of `x`. |  |
| `number math.acos(x)` | Returns the arc cosine of `x`. |  |
| `number math.asin(x)` | Returns the arc sine of `x`. |  |
| `number math.atan(x)` | Returns the arc tangent of `x` in radians. |  |
| `number math.atan2(y, x)` | Returns the arc tangent of `y`/`x` (in radians) while using the signs of both parameters to find the quadrant of the result. |  |
| `number math.ceil(x)` | Returns the smallest integer larger than or equal to `x`. |  |
| `number math.clamp(x, min, max)` | Returns a number between `min` and `max`, inclusive. |  |
| `number math.cos(x)` | Returns the cosine of `x`, assumed to be in radians. |  |
| `number math.cosh(x)` | Returns the hyperbolic cosine of `x`. |  |
| `number math.deg(x)` | Returns the angle `x` (given in radians) in degrees. |  |
| `number math.exp(x)` | Returns the exponential of `x` with base e. |  |
| `number math.floor(x)` | Returns the largest integer smaller than or equal to `x`. |  |
| `number math.fmod(x, y)` | Returns the remainder of the division of `x` by `y` that rounds the quotient toward zero. |  |
| `number math.frexp(x)` | Splits a number into a mantissa and a base-two exponent. |  |
| `number math.ldexp(x, e)` | Multiplies a number by two raised to the given integer power. |  |
| `number math.log(x)` | Returns the natural logarithm of `x`. |  |
| `number math.log10(x)` | Returns the base-10 logarithm of `x`. |  |
| `number math.max(x, ...)` | Returns the maximum value among the numbers passed to the function. |  |
| `number math.min(x, ...)` | Returns the minimum value among the numbers passed to the function. |  |
| `number math.modf(x)` | Returns the integer and fractional parts of a number separately. |  |
| `number math.noise(x [, y [, z]])` | Returns a Perlin noise value. |  |
| `number math.pow(x, y)` | Raises the first number to the power of the second. |  |
| `number math.rad(x)` | Returns the angle `x` (given in degrees) in radians. |  |
| `number math.random([m [, n]])` | Returns a pseudorandom fraction with no arguments, or an integer in the requested inclusive range. |  |
| `void math.randomseed(x)` | Sets `x` as the seed for the pseudo-random generator. |  |
| `number math.sign(x)` | Returns `-1` if `x` is less than `0`, `0` if `x` equals `0`, or `1` if `x` is greater than `0`. |  |
| `number math.sin(x)` | Returns the sine of `x`, assumed to be in radians. |  |
| `number math.sinh(x)` | Returns the hyperbolic sine of `x`. |  |
| `number math.sqrt(x)` | Returns the square root of `x`. |  |
| `number math.tan(x)` | Returns the tangent of `x`, assumed to be in radians. |  |
| `number math.tanh(x)` | Returns the hyperbolic tangent of `x`. |  |

## Constants

| Signature | Description | Notes |
| --- | --- | --- |
| `number math.huge` | Positive infinity. |  |
| `number math.pi` | The value of pi. |  |
