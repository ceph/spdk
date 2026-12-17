Added `SPDK_RING_TYPE_MP_RTS_SC` and switched `spdk_thread` message rings to
it. Producers publish the tail with a compare-exchange, so a preempted
`spdk_thread_send_msg` caller does not block later callers.
