[&lt; back](..)

# perftest-file-4k-2-1

2026-12-28 18:04:56

refs/heads/fix/test-mirror-dynamic-ports

[ab99cf1](https://github.com/rawstor/librawstor/commit/ab99cf175baa5da0cd3162e7e2ea28fef3775fdb)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18486: Mon Dec 28 18:01:24 2026
  read: IOPS=594k, BW=2320MiB/s (2433MB/s)(22.7GiB/10001msec)
    slat (nsec): min=320, max=110780, avg=449.61, stdev=398.09
    clat (nsec): min=1955, max=135765, avg=2781.23, stdev=1094.03
     lat (usec): min=2, max=136, avg= 3.23, stdev= 1.19
    clat percentiles (nsec):
     |  1.00th=[ 2352],  5.00th=[ 2448], 10.00th=[ 2512], 20.00th=[ 2576],
     | 30.00th=[ 2608], 40.00th=[ 2672], 50.00th=[ 2704], 60.00th=[ 2736],
     | 70.00th=[ 2800], 80.00th=[ 2832], 90.00th=[ 2928], 95.00th=[ 3024],
     | 99.00th=[ 3568], 99.50th=[ 4832], 99.90th=[22656], 99.95th=[23680],
     | 99.99th=[24960]
   bw (  MiB/s): min= 2271, max= 2344, per=100.00%, avg=2322.31, stdev=17.75, samples=20
   iops        : min=581546, max=600182, avg=594512.40, stdev=4543.82, samples=20
  lat (usec)   : 2=0.01%, 4=99.29%, 10=0.37%, 20=0.09%, 50=0.25%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=51.63%, sys=48.35%, ctx=58, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5940986,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18496: Mon Dec 28 18:01:24 2026
  write: IOPS=9191, BW=35.9MiB/s (37.7MB/s)(359MiB/10001msec); 0 zone resets
    slat (nsec): min=500, max=33130, avg=1492.49, stdev=1287.32
    clat (usec): min=105, max=4489, avg=215.50, stdev=68.46
     lat (usec): min=106, max=4490, avg=217.00, stdev=68.46
    clat percentiles (usec):
     |  1.00th=[  151],  5.00th=[  163], 10.00th=[  167], 20.00th=[  174],
     | 30.00th=[  180], 40.00th=[  184], 50.00th=[  190], 60.00th=[  198],
     | 70.00th=[  212], 80.00th=[  245], 90.00th=[  326], 95.00th=[  351],
     | 99.00th=[  416], 99.50th=[  453], 99.90th=[  611], 99.95th=[  676],
     | 99.99th=[  979]
   bw (  KiB/s): min=34728, max=37696, per=100.00%, avg=36789.50, stdev=898.69, samples=20
   iops        : min= 8682, max= 9424, avg=9197.25, stdev=224.65, samples=20
  lat (usec)   : 250=80.89%, 500=18.78%, 750=0.29%, 1000=0.02%
  lat (msec)   : 2=0.01%, 4=0.01%, 10=0.01%
  cpu          : usr=4.89%, sys=3.06%, ctx=89709, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,91929,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2320MiB/s (2433MB/s), 2320MiB/s-2320MiB/s (2433MB/s-2433MB/s), io=22.7GiB (24.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=35.9MiB/s (37.7MB/s), 35.9MiB/s-35.9MiB/s (37.7MB/s-37.7MB/s), io=359MiB (377MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=108/478774, sectors=864/3830192, merge=0/0, ticks=83/30896, in_queue=30979, util=34.56%, aggrios=15/152037, aggsectors=432/2234684, aggrmerge=39/127298, aggrticks=7/4844, aggrin_queue=4851, aggrutil=29.96%
  nvme0n1: ios=30/0, sectors=864/0, merge=78/0, ticks=14/0, in_queue=14, util=0.05%
  nvme1n1: ios=0/304074, sectors=0/4469368, merge=0/254597, ticks=0/9688, in_queue=9688, util=29.96%
```
