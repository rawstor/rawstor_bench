[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-19 14:21:26

refs/heads/fix/quorum-recovery

[d8ca73f](https://github.com/rawstor/librawstor/commit/d8ca73ffa7371eb9ac518ed9847d3f48ccbd3eaa)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16887: Sat Dec 19 14:20:58 2026
  read: IOPS=11.0k, BW=43.0MiB/s (45.1MB/s)(430MiB/10001msec)
    slat (nsec): min=4358, max=46736, avg=5602.30, stdev=1667.71
    clat (usec): min=67, max=1433, avg=83.90, stdev=13.83
     lat (usec): min=72, max=1443, avg=89.50, stdev=14.65
    clat percentiles (usec):
     |  1.00th=[   70],  5.00th=[   71], 10.00th=[   73], 20.00th=[   74],
     | 30.00th=[   74], 40.00th=[   76], 50.00th=[   78], 60.00th=[   86],
     | 70.00th=[   93], 80.00th=[   96], 90.00th=[  100], 95.00th=[  106],
     | 99.00th=[  122], 99.50th=[  125], 99.90th=[  137], 99.95th=[  141],
     | 99.99th=[  155]
   bw (  KiB/s): min=38928, max=48712, per=100.00%, avg=44053.95, stdev=3121.72, samples=20
   iops        : min= 9732, max=12178, avg=11013.40, stdev=780.42, samples=20
  lat (usec)   : 100=90.62%, 250=9.38%, 500=0.01%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=20.99%, sys=29.35%, ctx=110100, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=110090,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16896: Sat Dec 19 14:20:58 2026
  write: IOPS=2079, BW=8318KiB/s (8518kB/s)(81.2MiB/10001msec); 0 zone resets
    slat (nsec): min=7253, max=39163, avg=9404.97, stdev=2018.18
    clat (usec): min=337, max=9347, avg=469.69, stdev=231.11
     lat (usec): min=347, max=9356, avg=479.09, stdev=231.13
    clat percentiles (usec):
     |  1.00th=[  359],  5.00th=[  371], 10.00th=[  383], 20.00th=[  404],
     | 30.00th=[  424], 40.00th=[  433], 50.00th=[  445], 60.00th=[  453],
     | 70.00th=[  465], 80.00th=[  482], 90.00th=[  523], 95.00th=[  586],
     | 99.00th=[  963], 99.50th=[ 1598], 99.90th=[ 4228], 99.95th=[ 5211],
     | 99.99th=[ 6325]
   bw (  KiB/s): min= 8016, max= 8545, per=100.00%, avg=8321.70, stdev=154.87, samples=20
   iops        : min= 2004, max= 2136, avg=2080.40, stdev=38.68, samples=20
  lat (usec)   : 500=85.71%, 750=12.39%, 1000=0.94%
  lat (msec)   : 2=0.59%, 4=0.26%, 10=0.12%
  cpu          : usr=5.13%, sys=6.52%, ctx=20803, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20798,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=43.0MiB/s (45.1MB/s), 43.0MiB/s-43.0MiB/s (45.1MB/s-45.1MB/s), io=430MiB (451MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8318KiB/s (8518kB/s), 8318KiB/s-8318KiB/s (8518kB/s-8518kB/s), io=81.2MiB (85.2MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/53403, sectors=0/1286600, merge=0/80716, ticks=0/7727, in_queue=7728, util=27.53%
```
