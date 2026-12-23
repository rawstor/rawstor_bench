[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-23 09:18:47

refs/heads/add/migrate-versions

[f281d0c](https://github.com/rawstor/librawstor/commit/f281d0c5bbabdb42ab457e606ceab32a4cdac28d)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16990: Wed Dec 23 09:18:11 2026
  read: IOPS=11.1k, BW=43.2MiB/s (45.3MB/s)(432MiB/10001msec)
    slat (nsec): min=4298, max=69621, avg=5471.36, stdev=1742.96
    clat (usec): min=66, max=1096, avg=83.71, stdev=13.63
     lat (usec): min=71, max=1102, avg=89.18, stdev=14.48
    clat percentiles (usec):
     |  1.00th=[   70],  5.00th=[   72], 10.00th=[   73], 20.00th=[   74],
     | 30.00th=[   75], 40.00th=[   76], 50.00th=[   78], 60.00th=[   82],
     | 70.00th=[   92], 80.00th=[   97], 90.00th=[  101], 95.00th=[  108],
     | 99.00th=[  125], 99.50th=[  128], 99.90th=[  139], 99.95th=[  143],
     | 99.99th=[  161]
   bw (  KiB/s): min=40080, max=47743, per=100.00%, avg=44235.70, stdev=2378.64, samples=20
   iops        : min=10020, max=11935, avg=11058.80, stdev=594.67, samples=20
  lat (usec)   : 100=89.11%, 250=10.89%, 500=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=21.46%, sys=28.48%, ctx=110556, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=110539,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16993: Wed Dec 23 09:18:11 2026
  write: IOPS=2000, BW=8004KiB/s (8196kB/s)(78.2MiB/10001msec); 0 zone resets
    slat (nsec): min=7233, max=50434, avg=9723.93, stdev=2351.83
    clat (usec): min=338, max=6580, avg=488.18, stdev=228.83
     lat (usec): min=347, max=6588, avg=497.91, stdev=228.87
    clat percentiles (usec):
     |  1.00th=[  359],  5.00th=[  375], 10.00th=[  392], 20.00th=[  412],
     | 30.00th=[  433], 40.00th=[  449], 50.00th=[  461], 60.00th=[  474],
     | 70.00th=[  490], 80.00th=[  515], 90.00th=[  553], 95.00th=[  611],
     | 99.00th=[  988], 99.50th=[ 2573], 99.90th=[ 3458], 99.95th=[ 3818],
     | 99.99th=[ 5211]
   bw (  KiB/s): min= 7232, max= 8480, per=100.00%, avg=8007.15, stdev=300.91, samples=20
   iops        : min= 1808, max= 2120, avg=2001.75, stdev=75.23, samples=20
  lat (usec)   : 500=74.49%, 750=23.23%, 1000=1.29%
  lat (msec)   : 2=0.44%, 4=0.50%, 10=0.05%
  cpu          : usr=5.57%, sys=6.09%, ctx=20019, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20012,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=43.2MiB/s (45.3MB/s), 43.2MiB/s-43.2MiB/s (45.3MB/s-45.3MB/s), io=432MiB (453MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8004KiB/s (8196kB/s), 8004KiB/s-8004KiB/s (8196kB/s-8196kB/s), io=78.2MiB (82.0MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/51172, sectors=0/1269672, merge=0/77456, ticks=0/8111, in_queue=8112, util=27.99%
```
