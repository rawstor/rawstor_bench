[&lt; back](..)

# perftest-file-4k-2-1

2026-12-10 12:33:26

refs/heads/code-coverage-agent/fix-188633334-911583424-134481b2-0f96-4fd1-aefa-790962ba3f62

[c2927cd](https://github.com/rawstor/librawstor/commit/c2927cdfcaea03dec45c6b954eb6e9fb66dbfdf0)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16954: Thu Dec 10 12:33:00 2026
  read: IOPS=435k, BW=1698MiB/s (1781MB/s)(16.6GiB/10001msec)
    slat (nsec): min=260, max=111455, avg=352.58, stdev=254.66
    clat (nsec): min=3134, max=150453, avg=4060.19, stdev=949.01
     lat (nsec): min=3475, max=150843, avg=4412.77, stdev=988.03
    clat percentiles (nsec):
     |  1.00th=[ 3600],  5.00th=[ 3696], 10.00th=[ 3760], 20.00th=[ 3824],
     | 30.00th=[ 3888], 40.00th=[ 3920], 50.00th=[ 3984], 60.00th=[ 4016],
     | 70.00th=[ 4080], 80.00th=[ 4128], 90.00th=[ 4256], 95.00th=[ 4384],
     | 99.00th=[ 5216], 99.50th=[ 7392], 99.90th=[15296], 99.95th=[18304],
     | 99.99th=[40192]
   bw (  MiB/s): min= 1632, max= 1738, per=100.00%, avg=1699.52, stdev=24.08, samples=20
   iops        : min=417944, max=445082, avg=435076.25, stdev=6164.43, samples=20
  lat (usec)   : 4=54.42%, 10=45.12%, 20=0.42%, 50=0.03%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=34.47%, sys=65.51%, ctx=62, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4348438,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16962: Thu Dec 10 12:33:00 2026
  write: IOPS=1679, BW=6717KiB/s (6879kB/s)(65.6MiB/10001msec); 0 zone resets
    slat (nsec): min=461, max=26889, avg=1341.40, stdev=918.31
    clat (usec): min=200, max=255990, avg=1193.99, stdev=7062.41
     lat (usec): min=201, max=255990, avg=1195.33, stdev=7062.43
    clat percentiles (usec):
     |  1.00th=[   241],  5.00th=[   277], 10.00th=[   302], 20.00th=[   347],
     | 30.00th=[   392], 40.00th=[   457], 50.00th=[   515], 60.00th=[   553],
     | 70.00th=[   594], 80.00th=[   644], 90.00th=[   775], 95.00th=[  1205],
     | 99.00th=[ 14877], 99.50th=[ 45351], 99.90th=[105382], 99.95th=[137364],
     | 99.99th=[198181]
   bw (  KiB/s): min= 1840, max=11496, per=100.00%, avg=6719.35, stdev=3193.98, samples=20
   iops        : min=  460, max= 2874, avg=1679.75, stdev=798.56, samples=20
  lat (usec)   : 250=1.89%, 500=45.56%, 750=41.78%, 1000=4.45%
  lat (msec)   : 2=3.26%, 4=0.93%, 10=0.88%, 20=0.41%, 50=0.39%
  lat (msec)   : 100=0.33%, 250=0.13%, 500=0.01%
  cpu          : usr=0.86%, sys=1.10%, ctx=17433, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,16794,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1698MiB/s (1781MB/s), 1698MiB/s-1698MiB/s (1781MB/s-1781MB/s), io=16.6GiB (17.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=6717KiB/s (6879kB/s), 6717KiB/s-6717KiB/s (6879kB/s-6879kB/s), io=65.6MiB (68.8MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/41937, sectors=16/1028976, merge=0/62468, ticks=54/18585, in_queue=18640, util=46.78%
```
