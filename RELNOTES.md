Release Notes
=============

* `leapsight-3.1.0`
  * Builds on OTP 27, 28 and 29: the type `maybe/1` of `riakc_datatype` is
    quoted, since `maybe` is a reserved word from OTP 27.
  * Depends on `riak_pb` `leapsight-3.1.0` (Leapsight/riak_pb), which builds
    on OTP 29.

* [`2.5.5`](https://github.com/basho/riak-erlang-client/issues?q=milestone%3Ariak-erlang-client-2.5.5)
  * [Add `node_confirms` option to PUT request](https://github.com/basho/riak-erlang-client/pull/371)
  * [Add gset support ](https://github.com/basho/riak-erlang-client/pull/373)
* [`2.5.0`](https://github.com/basho/riak-erlang-client/issues?q=milestone%3Ariak-erlang-client-2.5.0)
 * Adds HyperLogLog CRDT data type support
* [`2.4.1`](https://github.com/basho/riak-erlang-client/issues?q=milestone%3Ariak-erlang-client-2.4.1)
 * OTP 19 support via updated dependencies and a few platform defines
* [`2.4.0`](https://github.com/basho/riak-erlang-client/issues?q=milestone%3Ariak-erlang-client-2.4.0)
 * This release merges in the Riak timeseries code base from the `2.3.1-timeseries` and `2.3.2-timeseries` releases.
* [`2.1.2`](https://github.com/basho/riak-erlang-client/issues?q=milestone%3Ariak-erlang-client-2.1.2)
 * OTP 18 support
 * Fix processing of response from Riak when Riak generates an object's key [PR](https://github.com/basho/riak-erlang-client/pull/289)
