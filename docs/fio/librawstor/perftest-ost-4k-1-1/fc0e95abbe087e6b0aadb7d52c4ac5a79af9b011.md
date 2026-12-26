[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-26 12:29:37

refs/heads/main

[fc0e95a](https://github.com/rawstor/librawstor/commit/fc0e95abbe087e6b0aadb7d52c4ac5a79af9b011)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16687: Sat Dec 26 12:28:13 2026
  read: IOPS=22.7k, BW=88.5MiB/s (92.8MB/s)(885MiB/10001msec)
    slat (nsec): min=1442, max=42144, avg=1675.18, stdev=615.65
    clat (usec): min=31, max=543, avg=42.21, stdev= 5.33
     lat (usec): min=33, max=545, avg=43.88, stdev= 5.44
    clat percentiles (usec):
     |  1.00th=[   37],  5.00th=[   38], 10.00th=[   39], 20.00th=[   39],
     | 30.00th=[   40], 40.00th=[   41], 50.00th=[   42], 60.00th=[   43],
     | 70.00th=[   43], 80.00th=[   44], 90.00th=[   47], 95.00th=[   52],
     | 99.00th=[   62], 99.50th=[   67], 99.90th=[   84], 99.95th=[   91],
     | 99.99th=[  125]
   bw (  KiB/s): min=85200, max=95711, per=100.00%, avg=90697.75, stdev=3166.95, samples=20
   iops        : min=21300, max=23927, avg=22674.30, stdev=791.66, samples=20
  lat (usec)   : 50=93.65%, 100=6.32%, 250=0.03%, 500=0.01%, 750=0.01%
  cpu          : usr=14.12%, sys=34.35%, ctx=226649, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=226641,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16693: Sat Dec 26 12:28:13 2026
  write: IOPS=2730, BW=10.7MiB/s (11.2MB/s)(107MiB/10001msec); 0 zone resets
    slat (nsec): min=2093, max=31337, avg=2945.34, stdev=1089.32
    clat (usec): min=280, max=1327, avg=362.93, stdev=39.60
     lat (usec): min=282, max=1329, avg=365.88, stdev=39.69
    clat percentiles (usec):
     |  1.00th=[  297],  5.00th=[  310], 10.00th=[  318], 20.00th=[  330],
     | 30.00th=[  343], 40.00th=[  355], 50.00th=[  363], 60.00th=[  371],
     | 70.00th=[  379], 80.00th=[  388], 90.00th=[  404], 95.00th=[  420],
     | 99.00th=[  482], 99.50th=[  529], 99.90th=[  652], 99.95th=[  685],
     | 99.99th=[  971]
   bw (  KiB/s): min=10436, max=11320, per=100.00%, avg=10925.70, stdev=224.66, samples=20
   iops        : min= 2609, max= 2830, avg=2731.35, stdev=56.15, samples=20
  lat (usec)   : 500=99.32%, 750=0.64%, 1000=0.03%
  lat (msec)   : 2=0.01%
  cpu          : usr=1.88%, sys=4.66%, ctx=27306, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,27303,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=88.5MiB/s (92.8MB/s), 88.5MiB/s-88.5MiB/s (92.8MB/s-92.8MB/s), io=885MiB (928MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.7MiB/s (11.2MB/s), 10.7MiB/s-10.7MiB/s (11.2MB/s-11.2MB/s), io=107MiB (112MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/70327, sectors=8/1648328, merge=0/105772, ticks=0/26167, in_queue=26169, util=34.94%
```
