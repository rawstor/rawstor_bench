[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-20 10:44:37

refs/heads/add/object-migrate

[bec7f9a](https://github.com/rawstor/librawstor/commit/bec7f9af39af1a1d1c0d5d182ba30eadfbc58aba)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16666: Sun Dec 20 10:43:33 2026
  read: IOPS=334k, BW=1305MiB/s (1369MB/s)(12.7GiB/10001msec)
    slat (nsec): min=360, max=58066, avg=502.85, stdev=256.94
    clat (usec): min=2, max=157, avg= 5.29, stdev= 1.53
     lat (usec): min=3, max=157, avg= 5.79, stdev= 1.54
    clat percentiles (nsec):
     |  1.00th=[ 3376],  5.00th=[ 3600], 10.00th=[ 3824], 20.00th=[ 4448],
     | 30.00th=[ 4832], 40.00th=[ 4960], 50.00th=[ 5088], 60.00th=[ 5152],
     | 70.00th=[ 5280], 80.00th=[ 5536], 90.00th=[ 7328], 95.00th=[ 8512],
     | 99.00th=[ 9024], 99.50th=[12480], 99.90th=[17280], 99.95th=[20096],
     | 99.99th=[37632]
   bw (  MiB/s): min= 1280, max= 1318, per=100.00%, avg=1306.21, stdev= 9.45, samples=20
   iops        : min=327688, max=337601, avg=334389.65, stdev=2418.09, samples=20
  lat (usec)   : 4=13.97%, 10=85.38%, 20=0.60%, 50=0.05%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=45.98%, sys=54.00%, ctx=54, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3341924,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16670: Sun Dec 20 10:43:33 2026
  write: IOPS=965, BW=3864KiB/s (3957kB/s)(38.4MiB/10166msec); 0 zone resets
    slat (nsec): min=471, max=28121, avg=1617.37, stdev=1552.14
    clat (usec): min=188, max=241969, avg=2070.01, stdev=8628.93
     lat (usec): min=189, max=241969, avg=2071.63, stdev=8629.26
    clat percentiles (usec):
     |  1.00th=[   231],  5.00th=[   281], 10.00th=[   429], 20.00th=[   494],
     | 30.00th=[   529], 40.00th=[   553], 50.00th=[   578], 60.00th=[   627],
     | 70.00th=[   709], 80.00th=[   857], 90.00th=[  1483], 95.00th=[  7832],
     | 99.00th=[ 35390], 99.50th=[ 41157], 99.90th=[139461], 99.95th=[175113],
     | 99.99th=[242222]
   bw (  KiB/s): min=  248, max=10736, per=100.00%, avg=3929.50, stdev=3553.46, samples=20
   iops        : min=   62, max= 2684, avg=982.35, stdev=888.37, samples=20
  lat (usec)   : 250=2.08%, 500=19.39%, 750=51.63%, 1000=11.66%
  lat (msec)   : 2=7.20%, 4=1.73%, 10=1.82%, 20=2.39%, 50=1.75%
  lat (msec)   : 100=0.21%, 250=0.14%
  cpu          : usr=0.50%, sys=2.27%, ctx=19661, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,9820,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1305MiB/s (1369MB/s), 1305MiB/s-1305MiB/s (1369MB/s-1369MB/s), io=12.7GiB (13.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=3864KiB/s (3957kB/s), 3864KiB/s-3864KiB/s (3957kB/s-3957kB/s), io=38.4MiB (40.2MB), run=10166-10166msec

Disk stats (read/write):
  nvme0n1: ios=1/20958, sectors=8/645776, merge=0/31169, ticks=2/32616, in_queue=32617, util=48.82%
```
