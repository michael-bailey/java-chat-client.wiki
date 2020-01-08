# Java-Chat-Client

this is a chat client written in java, with the goals of being a secure communication service.

It's goals are: 

* Sending and receiving text based messages to other people.
* Discovering people using a combination of servers on the internet, people running the program on the local network (using multicast dns)
* saving contact and message data securely on each persons machine.
* data on the local machine will have check sums to ensure saved data has not been tampered with
* Passwords will never be stored!

The use of java allows us to easily port the program to any machine running the java (JVM version 1.13)
on platforms such as android sections of the code (such as base-lib) will be able to be ported easily.
for other platforms replacements for each part will have to be found
