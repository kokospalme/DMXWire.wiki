## API
### Master requests DMX Data from Slave (single channel)
```mermaid
sequenceDiagram
participant Master main.cpp
participant Master
participant Slave
participant Slave main.cpp

Master main.cpp ->> Master: initialize (masterRx_task())
Slave main.cpp ->> Slave: initialize (beginSlaveRX())
Slave main.cpp ->> Slave: Dmxwire.write(channel, value)

loop config.rxFramerate_ms
   Master->> Slave: request (ID, channel), 3 bytes
   Slave ->> Master: answer (channel, value), 3 bytes
   Note over Master, Slave: data OK, slave answers
   Master->> Slave: request (ID, channel), 3 bytes
   Master--> Master: timeout
   Note over Master, Slave: no answer from slave
end

Master main.cpp ->> Master: Dmxwire.read(channel)
Master ->> Master main.cpp: return value

```


>```void beginMasterTX(uint8_t scl, uint8_t sda, uint8_t slaveaddress, uint32_t clock)```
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
###Settings [CMD0] [CMD1]
* [0][0] write Settings to EEPROM
* [1][0] restart RX Device `void wirteSetting_restartSlave()`
* [2][0] hardreset RX device (set to default settings)
* [10][0] io Mode: TX dmx512
* [11][0] io Mode: TX nrf24
* [12][0] io Mode: TX dmx512
* [13][0] io Mode: TX nrf24
* [14][0] io Mode: dmx512 to nrf24
* [15][0] io Mode: nrf24 to dmx512
* [19][0] get io Mode
* [20][0] DMX512: get timeout for RX dmx512 (returns 0 if OK, 1 when timed out)
* [21][value] DMX512: set timeout for RX dmx512 
* [22][value] DMX512: set FPS (25 ... 50)
* [30][0] NRF24: get timeout for RX NRF24 (returns 0 if OK, 1 when timed out)
* [31][0] NRF24: get timeout for RX NRF24 (returns 0 if OK, 1 when timed out)
* [32][value] NRF24: get noise on channel x (returns 0...255 for a channel)
* [33][value] NRF24: set RX/TX channel x (0 ... 255)
* [33][256] NRF24: set RX/TX channel on Automode
* [34][0] NRF24: get RX/TX channel (returns  0 ... 255)