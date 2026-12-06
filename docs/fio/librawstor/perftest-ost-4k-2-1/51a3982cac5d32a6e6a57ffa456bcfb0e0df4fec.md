[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-06 21:20:09

refs/heads/main

[51a3982](https://github.com/rawstor/librawstor/commit/51a3982cac5d32a6e6a57ffa456bcfb0e0df4fec)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16949: Sun Dec  6 21:19:01 2026
  read: IOPS=69.3k, BW=271MiB/s (284MB/s)(2708MiB/10001msec)
    slat (nsec): min=271, max=64448, avg=1160.86, stdev=354.44
    clat (usec): min=18, max=681, avg=27.49, stdev= 5.37
     lat (usec): min=19, max=683, avg=28.65, stdev= 5.40
    clat percentiles (usec):
     |  1.00th=[   20],  5.00th=[   21], 10.00th=[   21], 20.00th=[   24],
     | 30.00th=[   25], 40.00th=[   27], 50.00th=[   28], 60.00th=[   29],
     | 70.00th=[   30], 80.00th=[   31], 90.00th=[   33], 95.00th=[   37],
     | 99.00th=[   43], 99.50th=[   45], 99.90th=[   53], 99.95th=[   58],
     | 99.99th=[  103]
   bw (  KiB/s): min=235664, max=292440, per=100.00%, avg=277441.30, stdev=14277.14, samples=20
   iops        : min=58916, max=73110, avg=69360.25, stdev=3569.28, samples=20
  lat (usec)   : 20=2.07%, 50=97.76%, 100=0.16%, 250=0.01%, 500=0.01%
  lat (usec)   : 750=0.01%
  cpu          : usr=27.73%, sys=59.16%, ctx=266387, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=693223,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16956: Sun Dec  6 21:19:01 2026
  write: IOPS=5046, BW=19.7MiB/s (20.7MB/s)(197MiB/10001msec); 0 zone resets
    slat (nsec): min=471, max=305432, avg=2851.11, stdev=2762.98
    clat (usec): min=243, max=4807, avg=392.93, stdev=132.14
     lat (usec): min=245, max=4813, avg=395.78, stdev=132.58
    clat percentiles (usec):
     |  1.00th=[  273],  5.00th=[  289], 10.00th=[  302], 20.00th=[  322],
     | 30.00th=[  338], 40.00th=[  351], 50.00th=[  363], 60.00th=[  379],
     | 70.00th=[  404], 80.00th=[  437], 90.00th=[  523], 95.00th=[  578],
     | 99.00th=[  709], 99.50th=[  955], 99.90th=[ 2073], 99.95th=[ 2507],
     | 99.99th=[ 3359]
   bw (  KiB/s): min=17624, max=20905, per=100.00%, avg=20198.80, stdev=840.87, samples=20
   iops        : min= 4406, max= 5226, avg=5049.65, stdev=210.23, samples=20
  lat (usec)   : 250=0.01%, 500=87.53%, 750=11.67%, 1000=0.30%
  lat (msec)   : 2=0.37%, 4=0.11%, 10=0.01%
  cpu          : usr=3.42%, sys=8.01%, ctx=46759, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,50474,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=271MiB/s (284MB/s), 271MiB/s-271MiB/s (284MB/s-284MB/s), io=2708MiB (2839MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=19.7MiB/s (20.7MB/s), 19.7MiB/s-19.7MiB/s (20.7MB/s-20.7MB/s), io=197MiB (207MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/119717, sectors=16/2645704, merge=0/187202, ticks=1/22616, in_queue=22618, util=35.70%
```
