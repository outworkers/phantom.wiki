Using Cassandra Counter Columns with phantom
=============================================

phantom supports using Counter columns out of the box. To learn about counters, first read [this](http://www.datastax.com/documentation/cql/3.0/cql/cql_using/use_counter_t.html). 

The companion test table is [here](https://github.com/newzly/phantom/blob/develop/phantom-test/src/test/scala/com/newzly/phantom/tables/CounterTableTest.scala).

The available operations and the tests are [here](https://github.com/newzly/phantom/blob/develop/phantom-test/src/test/scala/com/newzly/phantom/dsl/specialized/CounterColumnTest.scala).

```scala
import com.newzly.phantom.Implicits._
class CounterTableTest extends CassandraTable[CounterTableTest, CounterRecord] {

  object id extends UUIDColumn(this) with PartitionKey[UUID]
  object count_entries extends CounterColumn(this)

  def fromRow(row: Row): CounterRecord = {
    CounterRecord(id(row), count_entries(row))
  }
}

object CounterTableTest extends CounterTableTest {
  override val tableName = "counter_column_test"

}
```