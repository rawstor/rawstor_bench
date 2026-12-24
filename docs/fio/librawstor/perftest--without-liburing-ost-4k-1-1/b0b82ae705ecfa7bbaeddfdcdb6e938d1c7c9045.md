[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-24 21:16:37

refs/heads/del/vhost-qemu

[b0b82ae](https://github.com/rawstor/librawstor/commit/b0b82ae705ecfa7bbaeddfdcdb6e938d1c7c9045)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16713: Thu Dec 24 21:15:48 2026
  read: IOPS=16.3k, BW=63.6MiB/s (66.7MB/s)(636MiB/10001msec)
    slat (nsec): min=2353, max=53134, avg=2833.36, stdev=1006.19
    clat (usec): min=38, max=1197, avg=58.17, stdev=12.23
     lat (usec): min=41, max=1200, avg=61.00, stdev=12.23
    clat percentiles (usec):
     |  1.00th=[   42],  5.00th=[   43], 10.00th=[   44], 20.00th=[   46],
     | 30.00th=[   49], 40.00th=[   57], 50.00th=[   59], 60.00th=[   61],
     | 70.00th=[   66], 80.00th=[   70], 90.00th=[   73], 95.00th=[   77],
     | 99.00th=[   91], 99.50th=[   96], 99.90th=[  114], 99.95th=[  128],
     | 99.99th=[  163]
   bw (  KiB/s): min=52961, max=75432, per=100.00%, avg=65153.25, stdev=5704.86, samples=20
   iops        : min=13240, max=18858, avg=16288.25, stdev=1426.25, samples=20
  lat (usec)   : 50=32.47%, 100=67.20%, 250=0.33%
  lat (msec)   : 2=0.01%
  cpu          : usr=20.62%, sys=18.95%, ctx=162807, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=162798,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16719: Thu Dec 24 21:15:48 2026
  write: IOPS=1486, BW=5944KiB/s (6087kB/s)(58.1MiB/10001msec); 0 zone resets
    slat (nsec): min=3384, max=37238, avg=5116.89, stdev=2018.41
    clat (usec): min=415, max=43818, avg=666.97, stdev=744.55
     lat (usec): min=419, max=43823, avg=672.09, stdev=744.67
    clat percentiles (usec):
     |  1.00th=[  469],  5.00th=[  502], 10.00th=[  529], 20.00th=[  562],
     | 30.00th=[  586], 40.00th=[  611], 50.00th=[  635], 60.00th=[  660],
     | 70.00th=[  685], 80.00th=[  717], 90.00th=[  758], 95.00th=[  807],
     | 99.00th=[  914], 99.50th=[ 1037], 99.90th=[19792], 99.95th=[21103],
     | 99.99th=[22414]
   bw (  KiB/s): min= 5226, max= 6392, per=100.00%, avg=5946.80, stdev=276.01, samples=20
   iops        : min= 1306, max= 1598, avg=1486.60, stdev=69.13, samples=20
  lat (usec)   : 500=4.43%, 750=83.91%, 1000=11.08%
  lat (msec)   : 2=0.44%, 4=0.02%, 10=0.01%, 20=0.03%, 50=0.08%
  cpu          : usr=2.55%, sys=2.39%, ctx=14863, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,14862,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=63.6MiB/s (66.7MB/s), 63.6MiB/s-63.6MiB/s (66.7MB/s-66.7MB/s), io=636MiB (667MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=5944KiB/s (6087kB/s), 5944KiB/s-5944KiB/s (6087kB/s-6087kB/s), io=58.1MiB (60.9MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/37936, sectors=16/1290536, merge=0/55944, ticks=3/50438, in_queue=50444, util=38.27%
```
