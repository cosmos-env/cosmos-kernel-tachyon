# cosmos-kernel-tachyon

Linux-Tachyon: successor to Clear Linux's kernel work, adopting its patches and aggressive build flags.

Atlas package `com.cosmos.kernel.tachyon` (`kind: tool`). Select it in Cosmos tty1:

```sh
atlas install tachyon
sys kernel set tachyon
```

Traits (scheduler: EEVDF (Clear Linux lineage tuning); preempt: voluntary desktop; tick: Clear Linux-tuned; tcp: BBR (mainline)).
Features: Clear Linux patch lineage, aggressive compiler flags, throughput and security focus.
The config fragment lives in `.config/kernel/tachyon.config`; metadata in `app/kernel.json`.
