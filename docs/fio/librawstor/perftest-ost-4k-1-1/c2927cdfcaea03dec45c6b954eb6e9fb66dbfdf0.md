[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-10 12:33:26

refs/heads/code-coverage-agent/fix-188633334-911583424-134481b2-0f96-4fd1-aefa-790962ba3f62

[c2927cd](https://github.com/rawstor/librawstor/commit/c2927cdfcaea03dec45c6b954eb6e9fb66dbfdf0)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17191: Thu Dec 10 12:31:58 2026
  read: IOPS=11.6k, BW=45.4MiB/s (47.6MB/s)(454MiB/10001msec)
    slat (nsec): min=3937, max=47790, avg=4891.76, stdev=1585.19
    clat (usec): min=65, max=1194, avg=79.91, stdev=13.28
     lat (usec): min=69, max=1202, avg=84.80, stdev=14.00
    clat percentiles (usec):
     |  1.00th=[   68],  5.00th=[   69], 10.00th=[   71], 20.00th=[   72],
     | 30.00th=[   72], 40.00th=[   73], 50.00th=[   75], 60.00th=[   77],
     | 70.00th=[   84], 80.00th=[   93], 90.00th=[   97], 95.00th=[  102],
     | 99.00th=[  121], 99.50th=[  125], 99.90th=[  139], 99.95th=[  147],
     | 99.99th=[  176]
   bw (  KiB/s): min=42188, max=49856, per=100.00%, avg=46513.50, stdev=2086.21, samples=20
   iops        : min=10547, max=12464, avg=11628.35, stdev=521.55, samples=20
  lat (usec)   : 100=93.52%, 250=6.48%, 500=0.01%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=21.82%, sys=27.37%, ctx=116238, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=116229,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17196: Thu Dec 10 12:31:58 2026
  write: IOPS=2044, BW=8178KiB/s (8374kB/s)(79.9MiB/10001msec); 0 zone resets
    slat (nsec): min=6973, max=53830, avg=9549.19, stdev=2344.35
    clat (usec): min=328, max=12334, avg=477.72, stdev=299.86
     lat (usec): min=336, max=12343, avg=487.27, stdev=299.93
    clat percentiles (usec):
     |  1.00th=[  355],  5.00th=[  371], 10.00th=[  383], 20.00th=[  404],
     | 30.00th=[  420], 40.00th=[  433], 50.00th=[  449], 60.00th=[  465],
     | 70.00th=[  482], 80.00th=[  502], 90.00th=[  545], 95.00th=[  603],
     | 99.00th=[  857], 99.50th=[ 1549], 99.90th=[ 5014], 99.95th=[ 6521],
     | 99.99th=[11469]
   bw (  KiB/s): min= 7304, max= 8680, per=100.00%, avg=8181.20, stdev=406.56, samples=20
   iops        : min= 1826, max= 2170, avg=2045.25, stdev=101.68, samples=20
  lat (usec)   : 500=78.66%, 750=19.61%, 1000=1.00%
  lat (msec)   : 2=0.29%, 4=0.33%, 10=0.09%, 20=0.03%
  cpu          : usr=5.48%, sys=6.21%, ctx=20464, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20446,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=45.4MiB/s (47.6MB/s), 45.4MiB/s-45.4MiB/s (47.6MB/s-47.6MB/s), io=454MiB (476MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8178KiB/s (8374kB/s), 8178KiB/s-8178KiB/s (8374kB/s-8374kB/s), io=79.9MiB (83.7MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/52261, sectors=8/1243296, merge=0/79129, ticks=1/7588, in_queue=7590, util=27.90%
```
