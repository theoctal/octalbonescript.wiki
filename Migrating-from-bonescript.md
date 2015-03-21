OctalBoneScript(OBS) was fully API compatible with original bonescript until v0.4.12. In v1.0, we have introduced some BC breaks. We have listed below things which you should keep in mind if you are migrating from bonescript. 

If you are just starting with OBS and never used bonescript, skip this page, go ahead and read other section of this documentation for code examples.

**Debug Mode**
Debug mode can be activated for OBS as per below.

```JavaScript
DEBUG=bone node yourscript.js
```

**Differences from bonescript**

- __All callbacks now follow ```callback(err, resp)``` format as per NodeJs standards. This is a major BC break in v1.0.0. The previos format was ```callback(resp)```__
- Pins P8_7, P8_8, P8_9 have to be denoted as P8_07, P8_08, P8_09 in your code.
- ```pinMode``` function now takes only 3 arguments. Please also note that this function is fully __asynchronous__ and non-blocking therefore always use callback to know whether the pinMode execution has occured successfully. Its format is: ```pinmode(pin, direction, callback)```. Additional direction variable ```INPUT_PULLDOWN``` is also added. It asserts mode automatically and sets slew rate as fast by default.
- v1.0.0 introduces ```pinModeSync``` function which is fully synchronous and blocking function. If your code requires this kind of functionality, you have the option to use it.
- ```startAnalog(pin, callback)``` and ```stopAnalog(pin, callback)``` function added to start/stop analog output on pin.
- ```serialOpen``` and ```i2cOpen``` should now be used as ```serial.open``` and ```i2c.open```. Please check docs forlder for examples on this.
- Any serial or I2C capes are no longer required if you use OctalBoneScript. Just using above serial and I2C functions will be sufficient.