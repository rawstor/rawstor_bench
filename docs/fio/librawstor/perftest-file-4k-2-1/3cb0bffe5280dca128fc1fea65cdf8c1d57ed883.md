[&lt; back](..)

# perftest-file-4k-2-1

2026-12-28 08:50:00

refs/heads/worktree-test-port-isolation

[3cb0bff](https://github.com/rawstor/librawstor/commit/3cb0bffe5280dca128fc1fea65cdf8c1d57ed883)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18384: Mon Dec 28 08:39:42 2026
  read: IOPS=563k, BW=2200MiB/s (2307MB/s)(21.5GiB/10001msec)
    slat (nsec): min=300, max=231370, avg=367.35, stdev=378.79
    clat (usec): min=2, max=401, avg= 3.04, stdev= 1.22
     lat (usec): min=2, max=402, avg= 3.41, stdev= 1.29
    clat percentiles (nsec):
     |  1.00th=[ 2768],  5.00th=[ 2800], 10.00th=[ 2832], 20.00th=[ 2864],
     | 30.00th=[ 2928], 40.00th=[ 2960], 50.00th=[ 2992], 60.00th=[ 3024],
     | 70.00th=[ 3056], 80.00th=[ 3120], 90.00th=[ 3184], 95.00th=[ 3280],
     | 99.00th=[ 4048], 99.50th=[ 4960], 99.90th=[10304], 99.95th=[12096],
     | 99.99th=[44288]
   bw (  MiB/s): min= 1936, max= 2263, per=100.00%, avg=2200.78, stdev=72.78, samples=20
   iops        : min=495844, max=579458, avg=563399.90, stdev=18630.77, samples=20
  lat (usec)   : 4=98.96%, 10=0.86%, 20=0.17%, 50=0.01%, 100=0.01%
  lat (usec)   : 250=0.01%, 500=0.01%
  cpu          : usr=43.63%, sys=56.36%, ctx=107, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5631882,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18388: Mon Dec 28 08:39:42 2026
  write: IOPS=5514, BW=21.5MiB/s (22.6MB/s)(215MiB/10001msec); 0 zone resets
    slat (nsec): min=350, max=47832, avg=692.94, stdev=467.03
    clat (usec): min=200, max=14813, avg=361.70, stdev=176.26
     lat (usec): min=201, max=14814, avg=362.39, stdev=176.27
    clat percentiles (usec):
     |  1.00th=[  225],  5.00th=[  241], 10.00th=[  253], 20.00th=[  273],
     | 30.00th=[  289], 40.00th=[  310], 50.00th=[  338], 60.00th=[  359],
     | 70.00th=[  383], 80.00th=[  420], 90.00th=[  510], 95.00th=[  562],
     | 99.00th=[  685], 99.50th=[  824], 99.90th=[ 1811], 99.95th=[ 2245],
     | 99.99th=[ 9634]
   bw (  KiB/s): min=18728, max=23488, per=100.00%, avg=22066.55, stdev=1114.27, samples=20
   iops        : min= 4682, max= 5872, avg=5516.60, stdev=278.57, samples=20
  lat (usec)   : 250=8.61%, 500=80.50%, 750=10.28%, 1000=0.22%
  lat (msec)   : 2=0.31%, 4=0.06%, 10=0.01%, 20=0.01%
  cpu          : usr=1.26%, sys=3.31%, ctx=58857, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,55153,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2200MiB/s (2307MB/s), 2200MiB/s-2200MiB/s (2307MB/s-2307MB/s), io=21.5GiB (23.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=21.5MiB/s (22.6MB/s), 21.5MiB/s-21.5MiB/s (22.6MB/s-22.6MB/s), io=215MiB (226MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/126462, sectors=16/2552320, merge=0/186442, ticks=0/16668, in_queue=16673, util=39.04%
```
