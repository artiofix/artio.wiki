# FIX Gateway Overview

This charter was developed in accordance with the Lodestone Development Process and outlines the mission, scope, and expected contributions of the “FIX Gateway” Project. 

The FIX protocol is a widely used and deployed standard in the financial industry but interestingly enough, has not yet become a commodity: open source implementations are inefficient and the large majority of deployments still rely on third party solutions which often suffer from significant quality issues. 

Many financial companies build their own limited functionality FIX gateways for interfacing with clients and venues. The functionality is typically limited to what is required for trading: order flow, market data, trade reporting and drop copies. The vast remainder of the FIX specification is not needed and typically it is not implemented by such gateways. These implementations need to be low-latency, robust, and resilient. This is where most of the existing open source, and commercial vendor, implementations fall short in going for complete coverage of the FIX specification they sacrifice response time, quality, and resilience by spending insufficient effort or not having the required skills in these areas.

This project charter is a living document that will be updated from time to time to reflect the evolution of the mission, scope, and development processes.

## Mission

The FIX Gateway project mission is to produce a high-quality FIX gateway aimed at trading applications   in the Java low-latency space. The gateway should be resilient by design to cope with node failures and respond in a soft real-time fashion. Rather than providing a fully featured FIX implementation, the gateway should provide a restricted subset of the FIX specification focused on trading interactions.

## FIX Gateway 
FIX communication between two parties not only requires the FIX tag-value encoding mechanism and a TCP transport  integration, it also needs to:

* create and manage FIX sessions
* provide message parser as standalone resource for testing
* provide fail-over without data loss, to either local ‘clustered’ server(s) and/or to a remote installation
* support mainstream FIX protocols (4.2, 4.4)
* provide for specific FIX message type persistence
* audit all inbound and outbound messages in a human readable form
* provide support applications; monitoring (e.g. FIX link status), operations (e.g. FIX sequence number resets, logons) and configuration changes (e.g. modification of a client’s IP address)
* be easily extensible, it should be fairly trivial to insert client specific code which will be invoked at specific points in the message flow.  This code should have access to the FIX message and should be able to modify its content before posting it back to the FIX engine
* deliver session and engine events to connected applications 

## Design Principles

This project could leverage, or contribute back, components via the Reactive Services Toolkit project, including (but not limited to):

* Concurrent Data Structures
* Collections Data Structures that are GC and memory access pattern friendly
* Logging/Journalling of Messages
* Message Storage and Archiving
* Message Replication and Replay
* Node failure detection and cutover
* Syntax validation in the Gateway with semantic validation delegated to the application

## Project Management

The project will be managed according to the procedures and processes described in the Lodestone Development Process. 

## IP and Licensing

The project will conform to the Lodestone Intellectual Property Policy.  All code and other artefacts developed under this project will be licensed under the Apache License Version 2 ("APL2"). 