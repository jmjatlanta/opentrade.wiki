### These are the directories of a typical installation.

* `algos` - python algorithms, seems to include system trading logic for 2 example systems
* `build` - a place for compiled objects and binaries
* `imgs` - .pngs
* `logs` - a place for log files
* `scripts` - various python scripts
* `src` - c++ code for system
   * `3rd` - Third party utilities
      * `simple_web_server` - A web server
      * `simple_websocket_server` - A WebSocket server
   * `adapters` - interfaces to various brokers / data sources
      * `bpipe` - Bloomberg
      * `ctp` - ??
      * `fix42` - Generic FIX 4.2
      * `ib` - Interactive Brokers
      * `thinktrader_pb` - ThinkTrader
   * `algos` - Appears to be code for indicators to be used within systems
      * `peg` -
      * `pov` -
      * `smartroute` -
      * `twap` - Time Weighted Average Price
      * `vwap` - Volume Weighted Average Price
   * `fix` - Appears to provide an interface to FIX, and provide an implementation of a FIX source (reads from file). It is assumed this is for backtesting.
* `store` - a place to store the db
* `web` - stores the website html and .js

### Common files and their use (binaries, scripts, configuration)

* `./opentrade.conf` - the configuration file for the system
* `./opentrade` - A symbolic link to the binary that starts the application
* `./sim.conf` - Configures FIX simulator parameters (see `./src/fix`)