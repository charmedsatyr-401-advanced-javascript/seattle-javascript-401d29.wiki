### TCP (Transmission Control Protocol)

TCP is an important network protocol used in the transmission of data over networks.  A protocol, in the context of networks, is a a set of rules and procedures that govern how the transmission of data is carried out so that everyone in the world world does things the same way.

* TCP works with the Internet Protocol (IP). The IP part deals with addressing and forwarding of data packets from source to destination. The TCP part manages the reliability of the transmission.

* Data is transmitted in packets over the internet.

* It's done in layers (the protocol stack), each protocol doing something complementary to what others are doing.

* TCP numbers its packets. It makes sure they have a deadline to meet their destination. It accepts an `ACK` or acknowledgement packet each time it sends something; late or out-of-order packets are not acknowledged.

* TPC doesn't use IP addresses. Instead, it uses numbers provided by the device it is working on called a port. The port numbers are conventionally reserved for different things.