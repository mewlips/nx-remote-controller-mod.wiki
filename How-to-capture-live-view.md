There is a way to capture a screenshot on nx500/nx1.

See the link below.

https://github.com/ottokiksmaler/nx500_nx1_modding/blob/master/Enable-Screenshot.md

Using the 'strace' utility, you can figure out how to di-camera-app capture the screen and save it as JPG file.

strace is included in nx-remote-controller-mod.

    [root@drime5 ~]# cd /opt/usr/apps/nx-remote-controller-mod
    [root@drime5 nx-remote-controller-mod]# ps ax | grep di-camera-app
     249 ?        S<sl  73:39 /usr/apps/com.samsung.di-camera-app/bin/di-camera-app
     799 pts/0    SN+    0:00 grep di-camera-app
    [root@drime5 nx-remote-controller-mod]# chroot tools strace -p 249

If you run strace command above, you will see a lot of logs.
Then press EV button and OK button. And capture the logs and find the 'save_screen_enable.txt' word.

```
open("/mnt/mmc/save_screen_enable.txt", O_RDONLY) = 37
fstat64(37, {st_mode=S_IFREG|0755, st_size=4, ...}) = 0
mmap2(NULL, 4096, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0xb3680000
read(37, "\2\0\0\0", 512)               = 4
close(37)                               = 0
munmap(0xb3680000, 4096)                = 0
mmap2(NULL, 1384448, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x6ead9000
open("/dev/mem", O_RDWR)                = 37
mmap2(NULL, 4096, PROT_READ|PROT_WRITE, MAP_SHARED, 37, 0x20830000) = 0x6ead8000
write(1, "ppu mainctrl = 103\n", 19)    = 19
write(1, "phys_addr = bba6bc00\n", 21)  = 21
mmap2(NULL, 522496, PROT_READ|PROT_WRITE, MAP_SHARED, 37, 0xbba6b000) = 0x6ea58000
close(37)                               = 0
write(1, "screen addr = 6ea58c00, size = 5"..., 50) = 50
```

You can see the di-camera-app process opens the /dev/mem file and then call mmap function.
MAP_SHARED yay! We can read the video frame.
I tried to convert the above logs to the C code.

```C
    int fd = open("/dev/mem", O_RDWR);
    off_t pa_offset = 0xbba6bc00 & ~(sysconf(_SC_PAGE_SIZE) - 1);                   
    void *p = mmap(NULL, 522496, PROT_READ|PROT_WRITE, MAP_SHARED, fd, pa_offset);
    void *addr = p + (offset - pa_offset);
```

Variable addr points the start of the video frame. 522496 is almost the same size as 720 * 480 * 1.5 (= 518400).
The format of the video frame is probably seemed like one yv12 format.
I eventually found out that it was the nv12 format.
And each time the EV+OK button is pressed, I can see the changes of phys_addr.

```
    0xbbaea500,                                                                 
    0xbbb68e00,                                                                 
    0xbbbe7700,                                                                 
    0xbba6bc00,
```

That's it. Now, we can take a screenshot of the live view.

If you want to know more details, please see the code below.

[source](https://github.com/mewlips/nx-remote-controller-mod/blob/master/nx-remote-controller-daemon/nx-remote-controller-daemon.c)

