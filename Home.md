[![Build Status](https://travis-ci.org/outworkers/phantom.svg?branch=develop)](https://travis-ci.org/outworkers/phantom) [![Coverage Status](https://coveralls.io/repos/outworkers/phantom/badge.svg)](https://coveralls.io/r/outworkers/phantom) [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.websudos/phantom_2.10/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.websudos/phantom_2.10) [![Download](https://api.bintray.com/packages/websudos/oss-releases/phantom/images/download.svg) ](https://bintray.com/websudos/oss-releases/phantom/_latestVersion)
==============
Reactive type-safe Scala driver for Apache Cassandra/Datastax Enterprise

![phantom](https://s3-eu-west-1.amazonaws.com/websudos/oss/logos/phantom.png "Outworkers Phantom")

To stay up-to-date with our latest releases and news, follow us on Twitter: [@outworkers_uk](https://twitter.com/outworkers_uk).

If you use phantom, please consider adding your company to our list of adopters. Phantom is and will always be completely free and open source, 
but the more adopters our projects have, the more people from our company will actively work to make them better.

Adopters
========

This is a list of companies that have embraced phantom as part of their technology stack and using it in production environments. Phantom is the official Scala driver for Apache Cassandra and Datastax Enterprise, developed by Websudos, Datastax Inc partners. Phantom is nowadays the worldwide standard choice for integrating Cassandra in a Scala codebase.

- [CreditSuisse](https://www.credit-suisse.com/global/en/)
- [Pellucid Analytics](http://www.pellucid.com/)
- [Sphonic](http://www.sphonic.com/)
- [outworkers](https://www.websudos.com/)
- [Equens](http://www.equens.com/)
- [VictorOps](http://www.victorops.com/)
- [Socrata](http://www.socrata.com)
- [Wincor Nixdorf](http://www.wincor-nixdorf.com/)
- [Betfair](https://www.betfair.com)
- [Zendesk](https://www.zendesk.com)
- [Cake Solutions](http://www.cakesolutions.net)


Commercial support
===================
<a href="#table-of-contents">back to top</a>

We, the people behind phantom run a software development house specialised in Scala and NoSQL. If you are after enterprise grade
training or support for using phantom, [Websudos](http://websudos.com) is here to help!

We offer a comprehensive range of elite Scala development services, including but not limited to:

- Software development
- Remote contractors for hire
- Advanced Scala and Cassandra training


We are huge advocates of open source and we will open source every project we can! To read more about our OSS efforts, click [here](http://www.websudos.com/work).

Roadmap
========

While dates are not fixed, we will use this list to tell you about our plans for the future. If you have great ideas about what could benefit all phantom 
adopters, please get in touch. We are very happy and eager to listen.

- User defined types

We are working closely around the latest features in the Datastax Java driver and Apache Cassandra 2.1 to offer a fully type safe DSL for user defined types.
This feature is well in progress and you can expect to see it live roughly at the same time as the release of the Datastax 2.1 driver, planned for July 2014.

Some of the cool features include automatic schema generation, fully type safe referencing of fields and inner members of UDTs and fully type safe querying.

- Prepared statements(available as of 1.15.0)

- A new QueryBuilder(available as of 1.6.0)

- Zookeeper support(available as of 1.1.0).

- Reactive streams support(available as of 1.15.0)