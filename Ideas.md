If you want to discuss an idea please email the mailing list at wahjam@googlegroups.com.

## Public server browser

The connect dialog should include a list of public servers with information about who is connected.  This will make it quick and easy to join a jam session.

## Unicode support

Currently the NINJAM protocol includes no character encoding information.  The Windows client uses the native character encoding and therefore can result in gibberish when users have different encodings configured.  It should be possible to use Unicode properly, the tricky part is compatibility.

## Make stereo work

NINJAM audio channels are mono.  Therefore users that want stereo need to create two channels and set their pan to -1 and +1, respectively.  The client does not transmit or apply remote pan settings, therefore requiring all other users to manually pan the channels.  As a result stereo is impractical and should be improved to work automatically.

## Low latency software monitoring

The audio thread should not perform blocking operations like file I/O or synchronizing with lower-priority threads (especially if they perform blocking operations while holding the mutex).  Unfortunately the code violates these constraints today, resulting in poor latencies when using software monitoring.  This can be fixed by revamping the audio processing code to perform all blocking operations outside of the audio thread and communicating via a lock-free mechanism.

## Event-driven architecture instead of polling

Both client and server run a main loop that sleeps and polls for more work to do, rather than using an event-driven approach with select(2) or similar mechanisms.  The result is higher CPU usage than necessary and an inefficient architecture.  How much this matters is questionable since there are a lot of wakeups inherent in real-time audio, but it would be a cleaner architecture.

## Integrate server into client

The client could include the server so that users can simply click a "Host jam session" button instead of connecting to a remote server.  This way anyone can easily run a jam session for as long (or short) as they like and the session could be private or public.  This may require UPnP support in order to automatically configure port-forwarding.