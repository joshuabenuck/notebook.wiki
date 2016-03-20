### Tessel

Tessel is an interesting open source hardware project. It is programmed in JavaScript. In v1, they compile that down to Lua. In v2, they directly run node and also add support for USB ports.

### Resources

* [v1 docs](https://github.com/tessel/t1-docs)
* [v1 open source](https://tessel.io/opensource) - Contains links to schematics.
* [v1 firmware](https://github.com/tessel/t1-firmware)
* [Atmel ATTiny](http://www.atmel.com/images/doc8006.pdf) doc.
* [IR Module](https://github.com/tessel/ir-attx4) repo.

### v1 Status

v1 is [no longer supported](https://forums.tessel.io/t/tessel-1-ambient-attx4-error-invalid-response-from-crc-check/2156/15).

Unfortunately, the IR and Ambient modules are broken running the latest code. I found this searching for posts about 'Invalid response from CRC check'. This quote is taken from the above post.

> I spent a solid 4 hours trying to figure this out today but only ended up with blood, sweat, and tears.
> I tried three different versions of Tessel 1 firmware, 5 different versions of the ambient-attx4 driver
> and every published version of its two primary dependencies (attiny-common and avr-isp). I'm honestly not
> sure how it ever worked.

> There seem to be a confluence of issues at work here. For example, this [change](https://github.com/tessel/avr-isp/commit/4068737f5019b65acad19690d395110e45543d82) to use spi.send instead of
> spi.transfer seems to have caused the SPI chip select pin to get stuck low. I have no idea why (they have
> pretty much the same code paths). The Tessel 1 SPI bus also seems to be acting strangely where MOSI and MISO
> are identical sometimes (when they should have outgoing data on one and incoming data on the other). I am 
> utterly perplexed.

> In any case, the module functions just fine on Tessel 2. Seeing how we're not manufacturing, selling, or
> developing Tessel 1 anymore, I'm going to mark this issue as a won't fix. If anyone feels especially strongly
> about fixing this, I'm happy to share my notes from debugging. Sorry that I don't have a happier answer.
> -Jon

This has me considering use of my [[buspirate]] to directly interface with the module as it appears to run an attiny uC.

