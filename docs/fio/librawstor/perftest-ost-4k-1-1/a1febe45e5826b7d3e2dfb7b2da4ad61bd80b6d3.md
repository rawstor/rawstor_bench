[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-29 17:47:26

refs/heads/mds-pg/03-dbpool-ha

[a1febe4](https://github.com/rawstor/librawstor/commit/a1febe45e5826b7d3e2dfb7b2da4ad61bd80b6d3)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2379: Tue Dec 29 17:42:17 2026
  read: IOPS=19.8k, BW=77.2MiB/s (81.0MB/s)(772MiB/10001msec)
    slat (nsec): min=2003, max=37496, avg=3020.34, stdev=1203.97
    clat (usec): min=35, max=744, avg=46.95, stdev= 9.62
     lat (usec): min=37, max=746, avg=49.97, stdev=10.44
    clat percentiles (usec):
     |  1.00th=[   38],  5.00th=[   39], 10.00th=[   39], 20.00th=[   40],
     | 30.00th=[   40], 40.00th=[   41], 50.00th=[   43], 60.00th=[   46],
     | 70.00th=[   54], 80.00th=[   56], 90.00th=[   60], 95.00th=[   64],
     | 99.00th=[   77], 99.50th=[   80], 99.90th=[   90], 99.95th=[   94],
     | 99.99th=[  105]
   bw (  KiB/s): min=63688, max=91480, per=100.00%, avg=79118.10, stdev=6201.77, samples=20
   iops        : min=15922, max=22870, avg=19779.45, stdev=1550.45, samples=20
  lat (usec)   : 50=64.05%, 100=35.92%, 250=0.02%, 750=0.01%
  cpu          : usr=20.35%, sys=29.65%, ctx=197706, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=197703,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2383: Tue Dec 29 17:42:17 2026
  write: IOPS=2738, BW=10.7MiB/s (11.2MB/s)(107MiB/10001msec); 0 zone resets
    slat (nsec): min=3746, max=37356, avg=6843.76, stdev=1616.94
    clat (usec): min=243, max=31382, avg=357.07, stdev=572.84
     lat (usec): min=247, max=31390, avg=363.91, stdev=572.88
    clat percentiles (usec):
     |  1.00th=[  260],  5.00th=[  269], 10.00th=[  277], 20.00th=[  289],
     | 30.00th=[  306], 40.00th=[  322], 50.00th=[  330], 60.00th=[  343],
     | 70.00th=[  351], 80.00th=[  359], 90.00th=[  379], 95.00th=[  400],
     | 99.00th=[  660], 99.50th=[  922], 99.90th=[ 7111], 99.95th=[18744],
     | 99.99th=[20317]
   bw (  KiB/s): min= 9712, max=12064, per=100.00%, avg=10957.05, stdev=526.99, samples=20
   iops        : min= 2428, max= 3016, avg=2739.20, stdev=131.73, samples=20
  lat (usec)   : 250=0.07%, 500=97.93%, 750=1.26%, 1000=0.30%
  lat (msec)   : 2=0.17%, 4=0.09%, 10=0.10%, 20=0.06%, 50=0.02%
  cpu          : usr=4.88%, sys=5.81%, ctx=27383, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,27383,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=77.2MiB/s (81.0MB/s), 77.2MiB/s-77.2MiB/s (81.0MB/s-81.0MB/s), io=772MiB (810MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.7MiB/s (11.2MB/s), 10.7MiB/s-10.7MiB/s (11.2MB/s-11.2MB/s), io=107MiB (112MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/70719, sectors=0/1888120, merge=0/105563, ticks=0/50734, in_queue=50735, util=32.94%
```
