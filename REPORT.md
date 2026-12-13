# گزارش پروژه اول: پیاده‌سازی فراخوانی سیستمی `getppid` در H4X

## ۱. هدف
افزودن فراخوانی سیستمی جدید `getppid` که شناسه‌ی پردازه‌ی والد پردازه‌ی فراخوانی‌کننده را برمی‌گرداند، و افزودن دستور `getppid` به شل.

## ۲. تغییرات فایل‌ها

| فایل | تغییر | دلیل |
|---|---|---|
| `kernel/syscall.h` | افزودن `#define SYS_getppid 24` و افزایش `NSYSCALL` از ۲۴ به ۲۵ | شماره‌ی منحصربه‌فرد برای فراخوانی جدید؛ اندازه‌ی جدول `handlers` به `NSYSCALL` وابسته است |
| `kernel/syscall.c` | اعلان `sys_getppid` و ثبت آن در جدول `handlers` با `[SYS_getppid] = sys_getppid` | تابع `syscall()` شماره‌ی موجود در `a7` را در این جدول جستجو و تابع هسته را اجرا می‌کند |
| `kernel/sysproc.c` | پیاده‌سازی `sys_getppid` | منطق اصلی در هسته |
| `user/ulib.c` | تابع `getppid()` که `usyscall(SYS_getppid, ...)` را صدا می‌زند | رابط سطح کاربر (همان الگوی `getpid`) |
| `user/user.h` | اعلان `int getppid(void);` | قابل‌استفاده شدن در برنامه‌های کاربر |
| `user/sh.c` | افزودن دستور `getppid` و خط راهنما در `help` | آزمایش از داخل شل |

### تابع هسته
```c
int sys_getppid(struct trapframe *tf) {
  (void)tf;
  struct proc *p = myproc();
  return p ? p->parent_pid : -1;
}
```
تابع با `myproc()` رکورد پردازه‌ی جاری را می‌گیرد و فیلد `parent_pid` آن را برمی‌گرداند (این فیلد هنگام `allocproc` از `current->pid` پر می‌شود). اگر پردازه‌ی جاری وجود نداشته باشد، مقدار خطای `-1` برگردانده می‌شود (همان قرارداد `sys_getpid`).

## ۳. مسیر یک فراخوانی از برنامه‌ی کاربر تا هسته
1. شل دستور `getppid` را تشخیص می‌دهد و `getppid()` را در `user/ulib.c` صدا می‌زند.
2. `usyscall` شماره‌ی `SYS_getppid` (۲۴) را در رجیستر `a7` می‌گذارد و دستور `ecall` را اجرا می‌کند (گذار از حالت کاربر به حالت سرپرست).
3. سخت‌افزار به `trap.S` / `trap.c` می‌رود؛ رجیسترها در `trapframe` ذخیره می‌شوند و تله‌ی `ecall` به `syscall(tf)` تحویل داده می‌شود.
4. `syscall()` مقدار `tf->a7` را می‌خواند، `handlers[24]` یعنی `sys_getppid` را اجرا می‌کند و نتیجه را در `tf->a0` می‌نویسد.
5. با بازگشت از تله (`sret`)، اجرای برنامه‌ی کاربر ادامه می‌یابد و `a0` به‌عنوان مقدار بازگشتی `getppid()` خوانده می‌شود.

## ۴. مراحل آزمایش
```
make CROSS=riscv64-linux-gnu-     # یا فقط make در محیط دارای toolchain/کانتینر
scripts/run-qemu.sh
```
در QEMU دستور `getppid` در شل اصلی و سپس در شل‌های تودرتو (`shell`) اجرا شد و با خروجی `ps` مقایسه گردید.

### خروجی
```
H4X[1]:/$ getppid
getppid: pid 2, parent pid 1
H4X[1]:/$ ps
PID  STATE      NAME       PPID
1    SLEEPING  init  0
2    RUNNING  sh  1
H4X[1]:/$ shell
Entering shell level 2 (pid 3). Type exit to return.
H4X[2]:/$ getppid
getppid: pid 3, parent pid 2
H4X[2]:/$ ps
PID  STATE      NAME       PPID
1    SLEEPING  init  0
2    SLEEPING  sh  1
3    RUNNING  sh  2
H4X[2]:/$ shell
Entering shell level 3 (pid 4). Type exit to return.
H4X[3]:/$ getppid
getppid: pid 4, parent pid 3
```

### تحلیل
- شل اصلی: pid=2 و والد آن `init` با pid=1 است؛ ستون PPID در `ps` هم همین را نشان می‌دهد.
- شل سطح ۲: pid=3 و والد آن شل اصلی (pid=2).
- شل سطح ۳: pid=4 و والد آن شل سطح ۲ (pid=3).

خروجی `getppid` در هر سطح با ستون PPID دستور `ps` و با شناسه‌ی شل والد یکسان است.

### سایر دستورات
پس از تغییر، دستورات `hello`، `ls`، `pwd`، `echo`، `history`، `exit` و بازگشت از شل تودرتو همچنان درست کار کردند و `scripts/smoke-qemu.sh` با موفقیت (`QEMU smoke test passed`) اجرا شد.
