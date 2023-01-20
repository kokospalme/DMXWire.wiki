# DMXWire Wiki
## API
>`void beginMasterTX(uint8_t scl, uint8_t sda, uint8_t slaveaddress, uint32_t clock)`
>
> initalizes library for tramsmitting DMX Data over I2C bus. Once the library is initialized, the uC sends Data every x seconds (timing parameter: `DMXWIRE_INTERVAL_MS`) with help of a `Ticker` object and callback function `masterTXcallback()`
>
>see also:
>`void write(uint16_t channel, uint8_t value)`
>Example: `MasterTX_LC1_faderdemo.ino`



> `void beginSlaveRX(uint8_t scl, uint8_t sda, uint8_t slaveaddress, uint32_t clock)`
>
> inizializes library for receiving DMX Data over I2C bus. Data can be received with read().
>
> see also:
> `uint8_t read(uint16_t channel)`
> Examples:
> `SlaveRX_esp32.ino` receives data over Wire and prints it over Serial
> 'SlaveRX_TX512_simple.ino` receives Data over WIre and transmits it through [ESP32-DMX lib](https://github.com/kokospalme/ESP32-DMX)
> `SlaveRX_