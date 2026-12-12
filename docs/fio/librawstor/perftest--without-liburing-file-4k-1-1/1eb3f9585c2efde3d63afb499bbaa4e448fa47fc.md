[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-12 22:56:56

refs/heads/add/mds-reconfiguration-plans

[1eb3f95](https://github.com/rawstor/librawstor/commit/1eb3f9585c2efde3d63afb499bbaa4e448fa47fc)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17007: Sat Dec 12 22:56:05 2026
  read: IOPS=314k, BW=1225MiB/s (1284MB/s)(12.0GiB/10001msec)
    slat (nsec): min=331, max=34751, avg=445.96, stdev=208.94
    clat (nsec): min=1843, max=55261, avg=2539.08, stdev=516.92
     lat (nsec): min=2203, max=55702, avg=2985.03, stdev=567.36
    clat percentiles (nsec):
     |  1.00th=[ 2096],  5.00th=[ 2160], 10.00th=[ 2224], 20.00th=[ 2352],
     | 30.00th=[ 2448], 40.00th=[ 2480], 50.00th=[ 2544], 60.00th=[ 2576],
     | 70.00th=[ 2608], 80.00th=[ 2640], 90.00th=[ 2736], 95.00th=[ 2800],
     | 99.00th=[ 3216], 99.50th=[ 3504], 99.90th=[10944], 99.95th=[11968],
     | 99.99th=[15936]
   bw (  MiB/s): min= 1200, max= 1231, per=100.00%, avg=1225.44, stdev= 7.84, samples=20
   iops        : min=307310, max=315330, avg=313712.90, stdev=2006.36, samples=20
  lat (usec)   : 2=0.08%, 4=99.60%, 10=0.08%, 20=0.24%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=45.26%, sys=54.72%, ctx=63, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3135367,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17008: Sat Dec 12 22:56:05 2026
  write: IOPS=4079, BW=15.9MiB/s (16.7MB/s)(159MiB/10001msec); 0 zone resets
    slat (nsec): min=551, max=19649, avg=1410.24, stdev=664.49
    clat (usec): min=164, max=31474, avg=242.91, stdev=270.81
     lat (usec): min=165, max=31476, avg=244.32, stdev=270.81
    clat percentiles (usec):
     |  1.00th=[  178],  5.00th=[  186], 10.00th=[  192], 20.00th=[  200],
     | 30.00th=[  212], 40.00th=[  229], 50.00th=[  237], 60.00th=[  243],
     | 70.00th=[  249], 80.00th=[  258], 90.00th=[  273], 95.00th=[  293],
     | 99.00th=[  400], 99.50th=[  494], 99.90th=[ 2040], 99.95th=[ 3851],
     | 99.99th=[ 9241]
   bw (  KiB/s): min=13643, max=17232, per=100.00%, avg=16326.55, stdev=834.71, samples=20
   iops        : min= 3410, max= 4308, avg=4081.55, stdev=208.83, samples=20
  lat (usec)   : 250=70.52%, 500=28.99%, 750=0.24%, 1000=0.05%
  lat (msec)   : 2=0.11%, 4=0.06%, 10=0.03%, 20=0.01%, 50=0.01%
  cpu          : usr=1.90%, sys=8.91%, ctx=82197, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,40803,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1225MiB/s (1284MB/s), 1225MiB/s-1225MiB/s (1284MB/s-1284MB/s), io=12.0GiB (12.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=15.9MiB/s (16.7MB/s), 15.9MiB/s-15.9MiB/s (16.7MB/s-16.7MB/s), io=159MiB (167MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/102580, sectors=8/2263848, merge=0/154067, ticks=11/15630, in_queue=15641, util=39.38%
```
