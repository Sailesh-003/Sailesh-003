I am an Embedded Software Engineer and upstream Linux kernel contributor working on:

* **DAMON** — data access monitoring framework for analyzing memory access patterns and optimizing memory management.
* **Remoteproc** — managing the lifecycle, firmware loading, and recovery of coprocessors and heterogeneous cores on modern SoCs.

### Accepted Patches

* Add a KUnit test to verify that `damos_walk()` rejects new requests when `walk_control_obsolete` is set — [Lore Thread](https://lore.kernel.org/damon/20260612062337.2459-1-saileshnandanavanam@gmail.com/)
* Add a KUnit test verifying that `damon_call()` returns `-ECANCELED` when `call_controls_obsolete` is set and `0` immediately when it is unset with `repeat` enabled — [Lore Thread](https://lore.kernel.org/damon/20261118063755.37749-1-saileshnandanavanam@gmail.com/)
* Reject truncated command prefixes in `remoteproc` debugfs handlers using `sysfs_streq()` — [Lore Thread](https://lore.kernel.org/linux-remoteproc/20261116184230.1885-1-saileshnandanavanam@gmail.com/)
