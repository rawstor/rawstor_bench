[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-26 20:57:23

refs/heads/add/register-user-data

[9fa94a3](https://github.com/rawstor/librawstor/commit/9fa94a3a3b7eaa0937caaaf575afdc82e0e8ad91)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16994: Sat Dec 26 20:56:51 2026
  read: IOPS=9952, BW=38.9MiB/s (40.8MB/s)(389MiB/10001msec)
    slat (nsec): min=5480, max=47378, avg=6723.82, stdev=1929.76
    clat (usec): min=69, max=479, avg=92.42, stdev=14.16
     lat (usec): min=76, max=487, avg=99.15, stdev=15.13
    clat percentiles (usec):
     |  1.00th=[   78],  5.00th=[   79], 10.00th=[   81], 20.00th=[   82],
     | 30.00th=[   83], 40.00th=[   84], 50.00th=[   86], 60.00th=[   90],
     | 70.00th=[  101], 80.00th=[  109], 90.00th=[  112], 95.00th=[  119],
     | 99.00th=[  135], 99.50th=[  139], 99.90th=[  149], 99.95th=[  155],
     | 99.99th=[  167]
   bw (  KiB/s): min=33210, max=43136, per=100.00%, avg=39827.10, stdev=2834.74, samples=20
   iops        : min= 8302, max=10784, avg=9956.70, stdev=708.74, samples=20
  lat (usec)   : 100=69.69%, 250=30.31%, 500=0.01%
  cpu          : usr=23.58%, sys=25.47%, ctx=99540, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=99531,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17004: Sat Dec 26 20:56:51 2026
  write: IOPS=2087, BW=8349KiB/s (8550kB/s)(81.6MiB/10002msec); 0 zone resets
    slat (nsec): min=8336, max=58949, avg=10769.70, stdev=2627.35
    clat (usec): min=349, max=10593, avg=466.45, stdev=148.60
     lat (usec): min=359, max=10603, avg=477.22, stdev=148.65
    clat percentiles (usec):
     |  1.00th=[  367],  5.00th=[  383], 10.00th=[  392], 20.00th=[  412],
     | 30.00th=[  429], 40.00th=[  445], 50.00th=[  457], 60.00th=[  465],
     | 70.00th=[  482], 80.00th=[  498], 90.00th=[  523], 95.00th=[  562],
     | 99.00th=[  734], 99.50th=[  947], 99.90th=[ 2114], 99.95th=[ 2704],
     | 99.99th=[ 3720]
   bw (  KiB/s): min= 7839, max= 8712, per=100.00%, avg=8353.60, stdev=220.74, samples=20
   iops        : min= 1959, max= 2178, avg=2088.35, stdev=55.27, samples=20
  lat (usec)   : 500=81.91%, 750=17.22%, 1000=0.42%
  lat (msec)   : 2=0.33%, 4=0.11%, 20=0.01%
  cpu          : usr=6.49%, sys=6.58%, ctx=20880, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20877,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=38.9MiB/s (40.8MB/s), 38.9MiB/s-38.9MiB/s (40.8MB/s-40.8MB/s), io=389MiB (408MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8349KiB/s (8550kB/s), 8349KiB/s-8349KiB/s (8550kB/s-8550kB/s), io=81.6MiB (85.5MB), run=10002-10002msec

Disk stats (read/write):
  sda: ios=0/53443, sectors=0/1335264, merge=0/80896, ticks=0/7153, in_queue=7155, util=26.12%
```
