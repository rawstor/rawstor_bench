[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-27 01:00:33

refs/heads/fix/reconstruct-versions

[eecbee3](https://github.com/rawstor/librawstor/commit/eecbee3c3c5eab87644f18a44aed12b515b9bbc1)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16704: Sun Dec 27 00:46:06 2026
  read: IOPS=16.8k, BW=65.7MiB/s (68.9MB/s)(657MiB/10001msec)
    slat (nsec): min=2063, max=33385, avg=2450.01, stdev=726.61
    clat (usec): min=33, max=750, avg=56.65, stdev=12.26
     lat (usec): min=36, max=753, avg=59.10, stdev=12.23
    clat percentiles (usec):
     |  1.00th=[   37],  5.00th=[   39], 10.00th=[   41], 20.00th=[   43],
     | 30.00th=[   48], 40.00th=[   54], 50.00th=[   58], 60.00th=[   64],
     | 70.00th=[   66], 80.00th=[   68], 90.00th=[   71], 95.00th=[   74],
     | 99.00th=[   85], 99.50th=[   90], 99.90th=[  106], 99.95th=[  115],
     | 99.99th=[  141]
   bw (  KiB/s): min=56200, max=78136, per=100.00%, avg=67286.10, stdev=6560.19, samples=20
   iops        : min=14050, max=19534, avg=16821.45, stdev=1640.01, samples=20
  lat (usec)   : 50=31.67%, 100=68.16%, 250=0.17%, 500=0.01%, 1000=0.01%
  cpu          : usr=17.64%, sys=19.63%, ctx=168140, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=168136,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16714: Sun Dec 27 00:46:06 2026
  write: IOPS=1601, BW=6408KiB/s (6562kB/s)(62.6MiB/10001msec); 0 zone resets
    slat (nsec): min=2916, max=39504, avg=4701.69, stdev=2286.99
    clat (usec): min=377, max=23722, avg=618.83, stdev=206.76
     lat (usec): min=381, max=23727, avg=623.53, stdev=206.82
    clat percentiles (usec):
     |  1.00th=[  465],  5.00th=[  506], 10.00th=[  529], 20.00th=[  553],
     | 30.00th=[  578], 40.00th=[  594], 50.00th=[  611], 60.00th=[  627],
     | 70.00th=[  652], 80.00th=[  668], 90.00th=[  709], 95.00th=[  734],
     | 99.00th=[  816], 99.50th=[  930], 99.90th=[ 1369], 99.95th=[ 2057],
     | 99.99th=[ 4883]
   bw (  KiB/s): min= 6028, max= 6672, per=100.00%, avg=6410.45, stdev=201.55, samples=20
   iops        : min= 1507, max= 1668, avg=1602.60, stdev=50.38, samples=20
  lat (usec)   : 500=4.17%, 750=92.60%, 1000=2.90%
  lat (msec)   : 2=0.27%, 4=0.04%, 10=0.01%, 50=0.01%
  cpu          : usr=2.50%, sys=2.31%, ctx=16025, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,16021,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=65.7MiB/s (68.9MB/s), 65.7MiB/s-65.7MiB/s (68.9MB/s-68.9MB/s), io=657MiB (689MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=6408KiB/s (6562kB/s), 6408KiB/s-6408KiB/s (6562kB/s-6562kB/s), io=62.6MiB (65.6MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/41338, sectors=8/1060128, merge=0/62159, ticks=1/31689, in_queue=31693, util=35.73%
```
