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
> inizializes RX device for receiving DMX Data over I2C bus. Data can be received with read().
>
> see also:
> `uint8_t read(uint16_t channel)`
> Examples:
> `SlaveRX_esp32.ino` receives data over Wire and prints it over Serial
> 'SlaveRX_TX512_simple.ino` receives Data over WIre and transmits it through [ESP32-DMX lib](https://github.com/kokospalme/ESP32-DMX)
> `SlaveRX_TX512.ino`


## settings over Wire
Settings can be written directly to the RX device with `bool writeSetting(uint8_t iD, int value)`. Each setting has its own iD. Alternatively you can set Settings with dedicated functions(e.g. writeSetting_)
###Settings [iD] [value]
* [0][0] write Settings to EEPROM
* [0][-1] restart RX Device `void wirteSetting_restartSlave()`
* [0][-2] hardreset RX device (set to default settings)
* [1][0] io Mode: RX dmx512
* [1][1] io Mode: RX nrf24
* [1][2] io Mode: TX dmx512
* [1][3] io Mode: TX nrf24
* [1][4] io Mode: dmx512 to nrf24
* [1][5] io Mode: nrf24 to dmx512
* [2][0] DMX512: get timeout for RX dmx512 (returns 0 if OK, 1 when timed out)
* [2][value] DMX512: set FPS (25 ... 50)
* [3][1] NRF24: get timeout for RX NRF24 (returns 0 if OK, 1 when timed out)
* [4][value] NRF24: get noise on channel x (returns 0...255 for a channel)
* [4][-1] NRF24: get RX/TX channel (returns  0 ... 255)
* [5][value] NRF24: set RX/TX channel x (0 ... 255)
* [5][-1] NRF24: set RX/TX channel on Automode