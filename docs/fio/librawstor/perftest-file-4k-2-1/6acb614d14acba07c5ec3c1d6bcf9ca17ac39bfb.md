[&lt; back](..)

# perftest-file-4k-2-1

2026-12-14 08:40:09

refs/heads/add/mds-writer-takeover

[6acb614](https://github.com/rawstor/librawstor/commit/6acb614d14acba07c5ec3c1d6bcf9ca17ac39bfb)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17149: Mon Dec 14 08:39:05 2026
  read: IOPS=680k, BW=2656MiB/s (2785MB/s)(25.9GiB/10001msec)
    slat (nsec): min=236, max=391725, avg=322.40, stdev=325.64
    clat (nsec): min=1724, max=394149, avg=2485.61, stdev=943.86
     lat (usec): min=2, max=398, avg= 2.81, stdev= 1.02
    clat percentiles (nsec):
     |  1.00th=[ 2096],  5.00th=[ 2192], 10.00th=[ 2256], 20.00th=[ 2320],
     | 30.00th=[ 2352], 40.00th=[ 2384], 50.00th=[ 2416], 60.00th=[ 2448],
     | 70.00th=[ 2512], 80.00th=[ 2544], 90.00th=[ 2640], 95.00th=[ 2704],
     | 99.00th=[ 3056], 99.50th=[ 3760], 99.90th=[20096], 99.95th=[21376],
     | 99.99th=[22400]
   bw (  MiB/s): min= 2607, max= 2686, per=100.00%, avg=2657.57, stdev=17.89, samples=20
   iops        : min=667556, max=687690, avg=680337.75, stdev=4579.64, samples=20
  lat (usec)   : 2=0.12%, 4=99.43%, 10=0.17%, 20=0.18%, 50=0.10%
  lat (usec)   : 100=0.01%, 250=0.01%, 500=0.01%
  cpu          : usr=46.00%, sys=53.98%, ctx=57, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=6799608,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17153: Mon Dec 14 08:39:05 2026
  write: IOPS=9560, BW=37.3MiB/s (39.2MB/s)(374MiB/10001msec); 0 zone resets
    slat (nsec): min=427, max=29925, avg=1294.21, stdev=1161.73
    clat (usec): min=103, max=5078, avg=207.32, stdev=63.66
     lat (usec): min=104, max=5078, avg=208.61, stdev=63.65
    clat percentiles (usec):
     |  1.00th=[  145],  5.00th=[  157], 10.00th=[  163], 20.00th=[  169],
     | 30.00th=[  176], 40.00th=[  180], 50.00th=[  186], 60.00th=[  192],
     | 70.00th=[  204], 80.00th=[  233], 90.00th=[  314], 95.00th=[  334],
     | 99.00th=[  383], 99.50th=[  408], 99.90th=[  474], 99.95th=[  594],
     | 99.99th=[ 1319]
   bw (  KiB/s): min=36480, max=39438, per=100.00%, avg=38263.30, stdev=971.58, samples=20
   iops        : min= 9120, max= 9859, avg=9565.70, stdev=242.89, samples=20
  lat (usec)   : 250=82.96%, 500=16.96%, 750=0.05%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%, 10=0.01%
  cpu          : usr=4.55%, sys=3.04%, ctx=94467, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,95616,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2656MiB/s (2785MB/s), 2656MiB/s-2656MiB/s (2785MB/s-2785MB/s), io=25.9GiB (27.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=37.3MiB/s (39.2MB/s), 37.3MiB/s-37.3MiB/s (39.2MB/s-39.2MB/s), io=374MiB (392MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=1/545009, sectors=8/4360072, merge=0/0, ticks=1/74270, in_queue=74271, util=34.80%, aggrios=0/161749, aggsectors=4/2515300, aggrmerge=0/152663, aggrticks=0/5548, aggrin_queue=5548, aggrutil=29.73%
  nvme0n1: ios=1/0, sectors=8/0, merge=0/0, ticks=0/0, in_queue=1, util=0.00%
  nvme1n1: ios=0/323498, sectors=0/5030600, merge=0/305327, ticks=0/11096, in_queue=11095, util=29.73%
```
