- [Introduction](https://github.com/YaxiongXiePrinceton/NG-Scope/wiki/1.-Introduction)
- [Build Instructions](https://github.com/YaxiongXiePrinceton/NG-Scope/wiki/2.-Build-Instructions)
  * [System Requirement](https://github.com/YaxiongXiePrinceton/NG-Scope/wiki/2.-Build-Instructions#system-requirement)
  * [Essential Libraries Requirement](https://github.com/YaxiongXiePrinceton/NG-Scope/wiki/2.-Build-Instructions#essential-libraries-requirement)
  * [RF front-end Driver](https://github.com/YaxiongXiePrinceton/NG-Scope/wiki/2.-Build-Instructions#rf-front-end-driver)
  * [NG-Scope Installation](https://github.com/YaxiongXiePrinceton/NG-Scope/wiki/2.-Build-Instructions#ng-scope-installation)
- [Execution Instructions](https://github.com/YaxiongXiePrinceton/NG-Scope/wiki/3.-Execution-Instructions)
  * [Execution](https://github.com/YaxiongXiePrinceton/NG-Scope/wiki/3.-Execution-Instructions#execution)
  * [Configuration](https://github.com/YaxiongXiePrinceton/NG-Scope/wiki/3.-Execution-Instructions#configuration)


NG-Scope is a versatile system designed to support the efficient decoding of control channels from multiple base stations. From a block-level processing perspective, data flows through NG-Scope as follows:

1. Signal Reception and Synchronization: NG-Scope receives wireless signals from a cell and performs cell synchronization using the PSS and SSS signals transmitted by the corresponding base station. This process ensures accurate timing alignment with the cell's subframes.

2. Subframe Segmentation: Upon successful synchronization, NG-Scope identifies the boundaries of each subframe and divides the received IQ data into segments of 1ms, representing individual subframes. All IQ segments are then stored inside a dedicated subframe buffer.

3. Parallel DCI Decoding: NG-Scope optimizes its performance by implementing a thread pool for DCI decoding. Multiple decoder instances are spawned to efficiently decode the control channel of each cell simultaneously. By doing so, the system avoids excessive subframe buffering and ensures real-time processing.

4. DCI Message Storage: The decoded DCI messages are temporarily stored inside a DCI buffer. As the decoding occurs in parallel, the sequence of decoded DCIs may not be in chronological order initially.

5. Status Tracker: To handle the out-of-order decoded DCIs, NG-Scope implements a Status Tracker. This component fetches the decoded DCIs from the buffer, orders them sequentially, and stores them in a ring buffer. Each cell has a separate ring buffer to maintain its decoded DCI messages.

6. DCI Logging: With the DCIs now properly ordered by the Status Tracker, NG-Scope implements a DCI logger to log the decoded DCIs. The logged DCIs are presented in the correct order, providing a clear and accurate representation of the control channel data.

7. GUI Visualization: NG-Scope goes a step further by implementing a user-friendly GUI that allows users to visualize the decoded DCI messages. This intuitive interface enhances the overall user experience and facilitates data interpretation.

8. DCI Streaming via Network: To enable remote access and sharing of decoded DCIs, NG-Scope includes a DCI Sink. This component streams the decoded DCIs to remote locations via the network, allowing seamless data transfer and analysis.

9. Real-Time Processing Library: NG-Scope incorporates a powerful real-time processing library that operates on the DCIs stored inside the ring buffer. Standard functions, such as calculating the cell's bandwidth usage and the capacity of individual mobile devices, are provided. Additionally, the library is designed to be easily extensible for the implementation of further functionalities.

In conclusion, NG-Scope offers a comprehensive and efficient workflow for decoding control channels from multiple base stations. Its parallel processing capabilities, intelligent data ordering, and user-friendly features make it an invaluable tool for analyzing and interpreting cellular communication data in real-time.