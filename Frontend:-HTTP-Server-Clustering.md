Clustering is supported via workers model and multi-processing.

To set up a horizontal cluster, define the settings in the file `frontend/server/conf/cluster.json`.

An example is documented below
```
{
"workers" : 0,
"min_workers" : 2
}
```

The `workers` can be set to `0`, in which case the number of optimum workers is automatically calculated based on the number of CPU cores. The `min_workers` setting can be used to control the minimum workers, so at least that amount of worker processes are created, no matter how many cores the machine has.

The cluster is self-healing, so if a worker dies, it is auto-restarted. All the workers share the same server port and IP.