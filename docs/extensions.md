1. Metrics for all Binance Instruments
- For each instrument would need to have the same producer/consumer system, GIL restricts processing to occur in parallel, but is released for I/O.
- Binance streams allow for 1024 streams per connection, and binance has well over 1000 spot pairs/instruments
- Therefore there is a couple main options here. The first would be that we do a greedy approach for each connection, so the first connection would have 1024 streams the second would have 300-400 and thats it. However this is a lot of messages from a lot of different streams on a single stream, therefore can expect risks of kernel buffer overflow and potential loss of messages, however this would be much easier to implement as only 2-4 connections are handled.
- Another option would be to do a round robin approach for the amount of cores on the machine, so we have N connections where N is the amount of cores in the machine and we split the streams evenly. The reason we do this as each core can in parallel do I/O operations for each connection, also we are spreading the message memory load in terms of kernel buffers, as more connections means more recieve buffer memory. However when recv returns data for mutliple connections in which overlap then the GIL will be acquired again and only one thread will run for a single connection to process. We have to deal with this in python with no real workaround.
- One thing we can do to make this better potentially is do processing in batches, so we grab multiple messages from the kernel buffer at once and process all so we require less overhead from recv, however this is small gains.
- The preferred approach here would be the round robin approach as GIL is released and we get more recieve buffer memory.

- The next change that would be required is the handling of the message queue. currently there is one queue for a single instrument, so we have two choices to keep a single queue or have a seperate queue for each instrument. The overhead of sepearate queues for each instrument is a lot, thats over 1000 queues, therefore I think its better to have a single queue which is much larger, doing this we would need some way of identifying the instrument after getting from the queue.
- In an ideal world we would be able to process multiple instruments messages in parallel as they are independent, however on python this is simply not possible. If this was to be done in a language like C++ we would need some thread pool which would acquire a thread on the consumer side when a message was popped, the only thing is how does this work how do you poll over a 1000 queues at once. But then I guess the architecture of this would be different in cpp, we probably would have paralell recv one ach connection and then just each thread does the processing from there, saving the consumer/producer passover
- Nonetheless, I think the best option for this particular application is have a single large message queue, because we aren't missing out on any execution efficiency and it's simple to implement.

- If we maintain a single queue, then the consumer side stays fairly similar, the main difference will be on the metrics side and ensuring MetricsManager is able to support all the isntruments, so each instrument has its own Metrics objects. 
- MetricsManager can handle this by upon new instrument it creates the metrics objects and the data structure is changed to store all of this

- The next part of this is the dashboard, every time interval (250, 500, 1000ms), we need to update metrics for all of the instruments (>1000)
- I don't believe this is very hard because we currently get the metrics data via metrics manager, therefore we implement functions in the metrics manager to get the data we need from ann instruments in an efficient way. and can update all pages of the dashboard accordingly
- There will need to be other styling related changes to the dashbaord such as Search bar for each instrument, main home page with the big name instruments etc.

2. Public facing metric API

3. More metrics