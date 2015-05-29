<ul>
  <li><a href="https://github.com/websudos/phantom/wiki/Tutorials,-issues-and-feature-requests.">Issues and questions</a></li>
  <li><a href="https://github.com/websudos/phantom/wiki">Adopters</a></li>
  <li><a href="#roadmap">Roadmap</a></li>
  <li><a href="#learning-phantom">Tutorials on phantom and Cassandra</a></li>
  <li><a href="#commercial-support">Commercial support</a></li>
  <li><a href="#integrating-phantom-in-your-project">Using phantom in your project</a></li>

<li>
  <p>Phantom columns</p>
  <ul>
    <li><a href="https://github.com/websudos/phantom/wiki/Primitive-columns">Primitive columns</a></li>
    <li><a href="https://github.com/websudos/phantom/wiki/Optional-primitive-columns">Optional primitive columns</a></li>
    <li><a href="https://github.com/websudos/phantom/wiki/Collection-columns">Collection columns</a></li>
    <li><a href="https://github.com/websudos/phantom/wiki/Collection-operators#collections-and-operators">Collection operators</a></li>
    <li><a href="https://github.com/websudos/phantom/wiki/Collection-operators#list-operators">List operators</a></li>
    <li><a href="https://github.com/websudos/phantom/wiki/Collection-operators#set-operators">Set operators</a></li>
    <li><a href="https://github.com/websudos/phantom/wiki/Collection-operators#map-operators">Map operators</a></li>
    <li><a href="#automated-schema-generation">Automated schema generation</a></li>
    <li>
      <p><a href="https://github.com/websudos/phantom/wiki/Partition-Key#indexing-columns">Indexing columns</a></p>
      <ul>
        <li><a href="https://github.com/websudos/phantom/wiki/Partition-Key#partition-key">PartitionKey</a></li>
        <li><a href="https://github.com/websudos/phantom/wiki/Partition-Key#primary-key">PrimaryKey</a></li>
        <li><a href="https://github.com/websudos/phantom/wiki/Partition-Key#secondary-index">SecondaryIndex</a></li>
        <li><a href="https://github.com/websudos/phantom/wiki/Partition-Key#clustering-order">ClusteringOrder</a></li>
      </ul>
    </li>
    <li><a href="#thrift-columns">Thrift columns</a></li>
  </ul>
</li>
<li><a href="#data-modeling-with-phantom">Data modeling with phantom</a></li>
<li>
  <p><a href="#querying-with-phantom">Querying with phantom</a></p>
  <ul>
    <li><a href="#common-query-methods">Common query methods</a></li>
    <li><a href="#select-queries">SELECT queries</a></li>
    <li><a href="#partial-select-queries">Partial SELECT queries</a></li>
    <li><a href="#where-and-operators">WHERE and AND clause operators</a></li>
    <li><a href="#create-queries">CREATE queries</a></li>
    <li><a href="#insert-queries">INSERT queries</a></li>
    <li><a href="#update-queries">UPDATE queries</a></li>
    <li><a href="#delete-queries">DELETE queries</a></li>
    <li><a href="#alter-queries">ALTER queries</a></li>
    <li><a href="#truncate-queries">TRUNCATE queries</a></li>
  </ul>
  
  <ul>
    <p>Basic query examples</p>
    <li><a href="#query-api">Query API</a></li>
    <li><a href="#scala-futures">Using Scala Futures</a></li>
    <li><a href="#scala-futures-examples">Examples with Scala Futures</a></li>
    <li><a href="#twitter-futures">Using Twitter Futures</a></li>
    <li><a href="#twitter-futures-examples">Examples with Twitter Futures</a></li>
  </ul>
  
<li>

  <ul>
    <p>Cassandra indexing</p>
    <li><a href="#partition-tokens">Using partition tokens</a></li>
    <li><a href="#partition-token-operators">Partition token operators</a></li>
    <li><a href="#compound-keys">Compound Keys</a></li>
    <li><a href="#composite-keys">Composite Keys</a></li>
    <li><a href="#time-series">Cassandra Time Series and ClusteringOrder</a></li>
    <li><a href="#secondary-keys">Secondary Keys</a></li>
  </ul>

<li><a href="#async-iterators">Asynchronous iterators</a></li>
<li>
  <p>Batch statements</p>
  <ul>
    <li><a href="#logged-batch-statements">LOGGED Batch statements</a></li>
    <li><a href="#counter-batch-statements">COUNTER Batch statements</a></li>
    <li><a href="logged-batch-statements">UNLOGGED Batch statements</a></li>
  </ul>
</li>


<li><a href="#thrift-integration">Thrift integration</a></li>

<li>
  <p><a href="apache-zookeeper-integration">Apache ZooKeeper integration</a></p>
  <ul>
    <li><a href="#zookeeper-connectors">ZooKeeper connectors</a></li>
    <li><a href="#the-simple-cassandra-connector">The simple Cassandra connector</a></li>
    <li><a href="#the-default-zookeeper-connector-and-default-zookeeper-manager">The DefaultZooKeeperConnector and DefaultZooKeeperManager</a></li>
    <li><a href="#using-a-zookeeper-instance">Using a ```com.websudos.util.zookeeper.ZooKeeperInstance```</a></li>
  </ul>
</li>

<li>
  <p><a href="#testing-utilities">The phantom testkit</a></p>
  <ul>
    <li><a href="#auto-embedded-cassandra">Auto-embeddeded Cassandra</a></li>
    <li><a href="#using-the-default-suite">Using the default PhantomCassandraSuite to write tests</a></li>
    <li><a href="#using-the-automated-tools">Using the phantom manager to auto-create, auto-migrate and auto-truncate tables</a></li>
    <li>
      <p><a href="#running-tests">Running the tests locally</a></p>
      <ul>
        <li><a href="#scalatest-support">ScalaTest support</a></li>
        <li><a href="#specs2-support">Specs2 support</a></li>
      </ul>
  </ul>
</li>

<li><a href="#contributors">Contributing to phantom</a></li>
<li><a href="#using-gitflow">Using GitFlow as a branching model</a></li>
<li><a href="#scala-style-guidelines">Scala style guidelines for contributions</a></li>
<li><a href="#copyright">Copyright</a></li>