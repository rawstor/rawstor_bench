[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-29 17:47:27

refs/heads/mds-pg/03-dbpool-ha

[a1febe4](https://github.com/rawstor/librawstor/commit/a1febe45e5826b7d3e2dfb7b2da4ad61bd80b6d3)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=3067: Tue Dec 29 17:46:06 2026
  read: IOPS=24.8k, BW=97.0MiB/s (102MB/s)(970MiB/10001msec)
    slat (nsec): min=882, max=56232, avg=4736.27, stdev=1725.11
    clat (usec): min=36, max=1352, avg=74.76, stdev=13.86
     lat (usec): min=39, max=1358, avg=79.50, stdev=14.18
    clat percentiles (usec):
     |  1.00th=[   40],  5.00th=[   53], 10.00th=[   67], 20.00th=[   70],
     | 30.00th=[   72], 40.00th=[   73], 50.00th=[   74], 60.00th=[   75],
     | 70.00th=[   77], 80.00th=[   83], 90.00th=[   90], 95.00th=[   97],
     | 99.00th=[  115], 99.50th=[  124], 99.90th=[  147], 99.95th=[  157],
     | 99.99th=[  204]
   bw (  KiB/s): min=88208, max=103984, per=100.00%, avg=99420.60, stdev=4248.32, samples=20
   iops        : min=22052, max=25996, avg=24855.10, stdev=1062.06, samples=20
  lat (usec)   : 50=4.56%, 100=91.65%, 250=3.78%, 500=0.01%, 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=38.95%, sys=42.42%, ctx=111546, majf=0, minf=43
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=248428,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=3073: Tue Dec 29 17:46:06 2026
  write: IOPS=3597, BW=14.1MiB/s (14.7MB/s)(141MiB/10001msec); 0 zone resets
    slat (nsec): min=1082, max=215732, avg=11224.63, stdev=4534.17
    clat (usec): min=340, max=9881, avg=542.63, stdev=237.98
     lat (usec): min=349, max=9890, avg=553.86, stdev=237.84
    clat percentiles (usec):
     |  1.00th=[  388],  5.00th=[  412], 10.00th=[  429], 20.00th=[  449],
     | 30.00th=[  469], 40.00th=[  482], 50.00th=[  502], 60.00th=[  523],
     | 70.00th=[  545], 80.00th=[  594], 90.00th=[  685], 95.00th=[  766],
     | 99.00th=[ 1074], 99.50th=[ 1516], 99.90th=[ 4752], 99.95th=[ 5473],
     | 99.99th=[ 8979]
   bw (  KiB/s): min=13912, max=14848, per=100.00%, avg=14399.50, stdev=281.19, samples=20
   iops        : min= 3478, max= 3712, avg=3599.85, stdev=70.28, samples=20
  lat (usec)   : 500=49.95%, 750=44.45%, 1000=4.42%
  lat (msec)   : 2=0.95%, 4=0.11%, 10=0.12%
  cpu          : usr=10.87%, sys=12.40%, ctx=34104, majf=0, minf=38
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,35983,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=97.0MiB/s (102MB/s), 97.0MiB/s-97.0MiB/s (102MB/s-102MB/s), io=970MiB (1018MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.1MiB/s (14.7MB/s), 14.1MiB/s-14.1MiB/s (14.7MB/s-14.7MB/s), io=141MiB (147MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/90979, sectors=0/2046264, merge=0/144208, ticks=0/12321, in_queue=12323, util=30.81%
```
