# What is iLink3 and who should use it?

FIXP session protocol with SBE message encoding.

https://www.cmegroup.com/confluence/display/EPICSANDBOX/iLink+3+Binary+Order+Entry?src=contextnavpagetreemode

The CME documentation provides details of how to 

# How does iLink3 relate to Artio?

iLink3 is an order entry protocol that Artio supports. Just in the same way that Artio supports different versions of the FIX protocol. That means that Artio will manage the iLink3 session protocol, and your application has to handle the business logic side of things for example sending orders and handling execution reports.

## Status

Tested in UAT with BrokerTec's iLink3 UAT system. Once CME releases AutoCert+ for BrokerTec iLink3 then the session level scenarios will be tested as well.

# Implementing iLink with Artio

## Setup your project

## Configuring and connecting to CME

## Sending Application / Business level messages.

## Receiving messages

## Handling NotApplied messages.

## Artio implementation differences compared to FIX

No Acceptor.
Engine never owns sessions, they disconnect on library timeout.
Additional slow consumer handling removed. As it's mostly of interest to acceptor based use cases. We just disconnect slow connections.
