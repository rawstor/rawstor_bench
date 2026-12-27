[&lt; back](..)

# perftest-file-4k-1-1

2026-12-27 22:31:40

refs/heads/worktree-test-port-isolation

[40fc27e](https://github.com/rawstor/librawstor/commit/40fc27e4beceeb3cb1d0a2f9dcd629e753de15e4)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18056: Sun Dec 27 22:07:48 2026
  read: IOPS=439k, BW=1716MiB/s (1800MB/s)(16.8GiB/10001msec)
    slat (nsec): min=442, max=82102, avg=547.58, stdev=316.91
    clat (nsec): min=1012, max=95265, avg=1509.16, stdev=518.15
     lat (nsec): min=1487, max=95752, avg=2056.74, stdev=635.34
    clat percentiles (nsec):
     |  1.00th=[ 1272],  5.00th=[ 1336], 10.00th=[ 1368], 20.00th=[ 1400],
     | 30.00th=[ 1416], 40.00th=[ 1448], 50.00th=[ 1464], 60.00th=[ 1496],
     | 70.00th=[ 1528], 80.00th=[ 1560], 90.00th=[ 1624], 95.00th=[ 1672],
     | 99.00th=[ 1928], 99.50th=[ 2224], 99.90th=[11200], 99.95th=[11968],
     | 99.99th=[17280]
   bw (  MiB/s): min= 1691, max= 1733, per=100.00%, avg=1717.42, stdev=11.39, samples=20
   iops        : min=433138, max=443806, avg=439658.75, stdev=2917.01, samples=20
  lat (usec)   : 2=99.21%, 4=0.55%, 10=0.07%, 20=0.17%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=51.12%, sys=48.86%, ctx=79, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4394383,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18084: Sun Dec 27 22:07:48 2026
  write: IOPS=2245, BW=8982KiB/s (9198kB/s)(87.7MiB/10001msec); 0 zone resets
    slat (nsec): min=1573, max=28662, avg=2270.32, stdev=1278.73
    clat (usec): min=285, max=3104, avg=442.44, stdev=71.88
     lat (usec): min=287, max=3106, avg=444.71, stdev=71.96
    clat percentiles (usec):
     |  1.00th=[  334],  5.00th=[  359], 10.00th=[  371], 20.00th=[  396],
     | 30.00th=[  408], 40.00th=[  424], 50.00th=[  437], 60.00th=[  449],
     | 70.00th=[  465], 80.00th=[  486], 90.00th=[  515], 95.00th=[  545],
     | 99.00th=[  619], 99.50th=[  709], 99.90th=[  988], 99.95th=[ 1287],
     | 99.99th=[ 2376]
   bw (  KiB/s): min= 8672, max= 9360, per=100.00%, avg=8986.25, stdev=173.73, samples=20
   iops        : min= 2168, max= 2340, avg=2246.50, stdev=43.41, samples=20
  lat (usec)   : 500=85.64%, 750=13.97%, 1000=0.29%
  lat (msec)   : 2=0.08%, 4=0.02%
  cpu          : usr=1.94%, sys=1.43%, ctx=22622, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,22458,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1716MiB/s (1800MB/s), 1716MiB/s-1716MiB/s (1800MB/s-1800MB/s), io=16.8GiB (18.0GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8982KiB/s (9198kB/s), 8982KiB/s-8982KiB/s (9198kB/s-9198kB/s), io=87.7MiB (92.0MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/57944, sectors=24/1203912, merge=0/87761, ticks=1/10242, in_queue=10244, util=37.91%
```
