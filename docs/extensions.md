1. Support for all Binance Instruments
- For each instrument would need to have the same producer/consumer system, GIL restricts processing to occur in parallel, but is released for I/O.
- Binance streams allow for 1024 streams per connection, and binance has well over 1000 spot pairs/instruments
- Therefore there is a couple main options here. The first would be that we do a greedy approach for each connection, so the first connection would have 1024 streams the second would have 300-400 and thats it. However this is a lot of messages from a lot of different streams on a single stream, therefore can expect risks of kernel buffer overflow and potential loss of messages, however this would be much easier to implement as only 2-4 connections are handled.
- Another option would be to do a round robin approach for the amount of cores on the machine, so we have N connectiosn where N is the amount of cores in the machine and we split the streams evenly. The reason we do this as each core can in parallel do I/O operations for each connection, also we are spreading the load in terms of kernel buffer overflow (I need to confirm this is how it works and there isnt a fixed amount, if this is the case its not really lessening the load). However when recv returns data for mutliple connectios in which overlap then the GIL will be acquired again and only one thread will run for a single connection to process. We have to deal with this in python with no real workaround.
- One thing we can do to make this better potentially is do processing in batches, so we grab multiple messages from the kernel buffer at once and process all so we require less overhead from recv, however this is small gains.

- The next change that would be required is 

2. Public facing metrics API

3. More metrics