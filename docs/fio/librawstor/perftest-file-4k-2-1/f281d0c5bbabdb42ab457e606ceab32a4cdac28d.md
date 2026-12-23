[&lt; back](..)

# perftest-file-4k-2-1

2026-12-23 09:18:47

refs/heads/add/migrate-versions

[f281d0c](https://github.com/rawstor/librawstor/commit/f281d0c5bbabdb42ab457e606ceab32a4cdac28d)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17073: Wed Dec 23 09:18:13 2026
  read: IOPS=358k, BW=1400MiB/s (1467MB/s)(13.7GiB/10001msec)
    slat (nsec): min=510, max=76209, avg=603.83, stdev=325.49
    clat (nsec): min=2936, max=103523, avg=4730.22, stdev=961.98
     lat (usec): min=3, max=104, avg= 5.33, stdev= 1.04
    clat percentiles (nsec):
     |  1.00th=[ 4256],  5.00th=[ 4384], 10.00th=[ 4448], 20.00th=[ 4512],
     | 30.00th=[ 4576], 40.00th=[ 4576], 50.00th=[ 4640], 60.00th=[ 4704],
     | 70.00th=[ 4704], 80.00th=[ 4768], 90.00th=[ 4896], 95.00th=[ 5024],
     | 99.00th=[ 6944], 99.50th=[13376], 99.90th=[20352], 99.95th=[22400],
     | 99.99th=[27264]
   bw (  MiB/s): min= 1370, max= 1433, per=100.00%, avg=1400.40, stdev=15.58, samples=20
   iops        : min=350928, max=366928, avg=358502.15, stdev=3988.71, samples=20
  lat (usec)   : 4=0.01%, 10=99.44%, 20=0.44%, 50=0.11%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=46.63%, sys=53.31%, ctx=726, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3583099,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17079: Wed Dec 23 09:18:13 2026
  write: IOPS=4649, BW=18.2MiB/s (19.0MB/s)(182MiB/10001msec); 0 zone resets
    slat (nsec): min=621, max=26690, avg=2648.95, stdev=1373.68
    clat (usec): min=241, max=8645, avg=426.04, stdev=203.37
     lat (usec): min=243, max=8647, avg=428.69, stdev=203.29
    clat percentiles (usec):
     |  1.00th=[  269],  5.00th=[  289], 10.00th=[  306], 20.00th=[  330],
     | 30.00th=[  351], 40.00th=[  371], 50.00th=[  392], 60.00th=[  412],
     | 70.00th=[  441], 80.00th=[  490], 90.00th=[  594], 95.00th=[  660],
     | 99.00th=[  824], 99.50th=[  971], 99.90th=[ 3949], 99.95th=[ 4686],
     | 99.99th=[ 6718]
   bw (  KiB/s): min=17531, max=19126, per=100.00%, avg=18606.05, stdev=447.57, samples=20
   iops        : min= 4382, max= 4781, avg=4651.40, stdev=111.92, samples=20
  lat (usec)   : 250=0.03%, 500=81.09%, 750=16.99%, 1000=1.43%
  lat (msec)   : 2=0.29%, 4=0.08%, 10=0.10%
  cpu          : usr=4.62%, sys=4.48%, ctx=48427, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,46497,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1400MiB/s (1467MB/s), 1400MiB/s-1400MiB/s (1467MB/s-1467MB/s), io=13.7GiB (14.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=18.2MiB/s (19.0MB/s), 18.2MiB/s-18.2MiB/s (19.0MB/s-19.0MB/s), io=182MiB (190MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/110141, sectors=0/2410072, merge=0/162064, ticks=0/14084, in_queue=14084, util=34.23%
```
