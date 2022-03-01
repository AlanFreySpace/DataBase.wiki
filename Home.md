
Stanford的那本书入门做个课程作业啥的够了。 然后Jim gray的书参照着实现产品系统的细节。然后David lomet的论文弄明白blink tree怎么实现细节。 再weikim的书弄懂实现redo/undo log的细节. 事务和故障恢复根源都是aries 这篇论文。到此单机版的dbms 没啥问题了。如果做replication，那就得去读分布式算法的书了。但大多没实现细节。所以你得去读mysql 或者postgres的replication源码实现了。再然后你想要跨data center, 你可以去读google spanner的实现细节。由此引出paxos你可以去好好读读。 Stanford 搞出来了个raft代替multi paxos你也可以借此机会好好研读。Nosql都不是dbms。什么Hbase, Cassandra, mongodb 源码别去看，看了误导你。 MySQL 看就看innodb实现，Postgres 倒是全读不错。另外推荐个轻量级的数据库，基于Jim gay 和weikum两本书实现的。产品级的项目，还开源。边看书边读这个db你就基本上什么都会了。项目名叫 affinityng

Transactional Information Systems: Theory, Algorithms, and the Practice of Concurrency Control and Recovery (The Morgan Kaufmann Series in Data Management Systems) 1st Edition
by Gerhard Weikum (Author), Gottfried Vossen (Author)

可以参考github上一些源码，大的设计思想去读SQLite的源码。
