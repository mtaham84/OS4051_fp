# گزارش پیش‌نویس مرحله ۱ (Stage 1) و راهنمای تحویل به مرحله ۲

> **پروژه پایانی درس سیستم‌عامل — نیمسال پاییز ۱۴۰۵**  
> دانشگاه علم و صنعت ایران (IUST)  
> مخزن: `https://github.com/mtaham84/OS4051_fp`  
> شاخه کاری: `student/team-two-stage-repair`  
> محدوده این سند: **فقط مرحله ۱ (بخش ۴ صورت پروژه) و راهنمای تحویل به نفر دوم**

---

## بخش اول: اطلاعات Git و مبنای پروژه

| مورد | مقدار |
| :--- | :--- |
| Repository URL | `https://github.com/mtaham84/OS4051_fp` |
| Working Branch | `student/team-two-stage-repair` |
| Base Branch | `main` *(شاخه `s-r/combined-two-flaw-lab` در این فورک وجود نداشت؛ کامیت اولیه `3516564` توسط طراح پروژه `raminkalantari96@gmail.com` بارگذاری شده است)* |
| Base Commit Hash | `06d8aafc12ceabb63908c8c385b149b2e82f30f0` (`06d8aaf`) |
| Stage 1 Fix Commit Hash | `aad9cffd39117c215ec6bdcd746d726cafaeec15` (`aad9cff`) |
| Stage 1 Commit Message | `repair stage 1 kernel invariant` |
| Changed Source File | `kernel/proc.c` (`+3` lines in `wakeup()`) |

> **یادداشت مهم بهداشت Git:** در کامیت اولیه مخزن (`3516564`) فایل‌های تولیدی Build (`fs.img`، `kernel/kernel`، `*.o`، `*.d`، `*.asm`، `*.sym`، `user/_*`، `user/usys.S` و `.gdbinit`) به‌صورت `tracked` ثبت شده‌اند؛ به همین دلیل پس از `make clean` یا `make`، این فایل‌ها در `git status --short` به‌صورت `M`/`D` نمایش داده می‌شوند. هیچ‌کدام از آن‌ها نباید در کامیت‌های مرحله ۱ یا ۲ وارد شوند.

---

## بخش دوم: مشخصات محیط اجرایی

| ابزار / مؤلفه | نسخه واقعی |
| :--- | :--- |
| سیستم‌عامل | `Ubuntu 24.04.5 LTS` (`noble`) |
| `git` | `git version 2.43.0` |
| `make` | `GNU Make 4.3` |
| `riscv64-linux-gnu-gcc` | `(Ubuntu 13.3.0-6ubuntu2~24.04.2) 13.3.0` |
| `riscv64-linux-gnu-ld` / `objdump` | `GNU Binutils for Ubuntu 2.42` |
| `qemu-system-riscv64` | `8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)` *(تأییدشده با `check-qemu-version >= 7.2`)* |
| `gdb-multiarch` | `GNU gdb (Ubuntu 15.1-1ubuntu1~24.04.1) 15.1` |
| `bc` | `1.07.1` |
| `gcc` (host) / `perl` | موجود در `/usr/bin/gcc` و `/usr/bin/perl` |

---

## بخش سوم: نشانه خطا و بازتولید پیش از اصلاح

### دستورات اجراشده
```bash
make clean
make TOOLPREFIX=riscv64-linux-gnu- CPUS=1 kernel/kernel fs.img
make TOOLPREFIX=riscv64-linux-gnu- CPUS=1 qemu
```

### نتیجه
* **Build:** موفق (`exit code 0`) — هیچ خطای محیطی یا خطای کامپایل وجود نداشت.
* **اجرای QEMU با `CPUS=1`:** با محدودیت زمانی ۱۰ ثانیه متوقف شد (`EXIT_CODE=124`).
* **خروجی واقعی سریال QEMU (۲۴ بایت، بدون بافرینگ):**
  ```text

  xv6 kernel is booting

  ```
* **آخرین خروجی معتبر:** `xv6 kernel is booting`
* **رسیدن به Shell قابل استفاده:** خیر (`init: starting sh` و اعلان `$ ` چاپ نشدند).
* **رفتار پس از توقف پیشرفت:** سیستم بدون `panic` یا خطای محیطی متوقف باقی می‌ماند.

---

## بخش چهارم: ردیابی با GDB (پیش از اصلاح)

### اتصال اولیه
```bash
# Terminal 1
make clean
make TOOLPREFIX=riscv64-linux-gnu- CPUS=1 qemu-gdb

# Terminal 2
make -s print-gdbport   # Output: 26000
gdb-multiarch kernel/kernel
```
```gdb
set pagination off
set architecture riscv:rv64
target remote :26000
continue
```

### ۱. وضعیت سیستم هنگام توقف پیشرفت (`SIGINT`)
```text
Program received signal SIGINT, Interrupt.
scheduler () at kernel/proc.c:441
441         intr_on();
#0  scheduler () at kernel/proc.c:441
#1  0x0000000080000e94 in main () at kernel/main.c:45
```
* `info locals`: `found = <optimized out>`, `p = <optimized out>`, `c = <optimized out>`
* `info args`: `No arguments.`
* زیرسیستم درگیر: **زمان‌بند و مدیریت وضعیت فرآیندها (`kernel/proc.c`)**.

### ۲. بررسی `struct proc`، `enum procstate` و جدول `proc[]`
```text
(gdb) ptype enum procstate
type = enum procstate {UNUSED, USED, SLEEPING, RUNNABLE, RUNNING, ZOMBIE}

(gdb) p proc[0]
pid = 1
state = SLEEPING
chan = 0x0
killed = 0
xstate = 0
parent = 0x0
kstack = 274877894656
pagetable = 0x87f55000
trapframe = 0x87f56000
cwd = 0x800208f0 <itable+24>
name = '\000' <repeats 15 times>

(gdb) p proc[1]
pid = 0, state = UNUSED, chan = 0x0

(gdb) p proc[2]
pid = 0, state = UNUSED, chan = 0x0
```
**نکته کلیدی:** تنها فرآیند ایجادشده (`PID 1`) در وضعیت **`SLEEPING` با `chan = 0x0`** گیر کرده است.

### ۳. ردیابی ایجاد فرآیند اول (`break userinit`)
```text
Breakpoint 1, userinit () at kernel/proc.c:220
#0  userinit () at kernel/proc.c:220
#1  0x0000000080000ef8 in main () at kernel/main.c:32
```
بلافاصله پس از `finish`:
* `proc[0].pid = 1`
* `proc[0].state = RUNNABLE`
* `proc[0].chan = 0x0`
* `info symbol proc[0].context.ra` → `forkret in section .text`

بنابراین مشکل در ایجاد فرآیند اول نیست؛ `PID 1` به‌درستی `RUNNABLE` ساخته می‌شود.

### ۴. ردیابی تغییر وضعیت به `SLEEPING` (`break forkret` + `watch proc[0].state`)
* در ورود به `forkret () at kernel/proc.c:514`: `pid = 1`, `state = RUNNING`.
* در `Hardware watchpoint 2: proc[0].state`:
  ```text
  Old value = RUNNING
  New value = SLEEPING
  sleep () at kernel/proc.c:569
  569         sched();
  #0  sleep () at kernel/proc.c:569
  #1  0x0000000080005b88 in virtio_disk_rw (b=b@entry=0x80018210 <bcache+24>,
      write=write@entry=0) at kernel/virtio_disk.c:290
  #2  0x0000000080002d28 in bread (dev=dev@entry=1, blockno=blockno@entry=1)
      at kernel/bio.c:98
  #3  0x0000000080003676 in readsb (sb=0x800208b8 <sb>, dev=1) at kernel/fs.c:35
  #4  fsinit (dev=dev@entry=1) at kernel/fs.c:44
  #5  0x0000000080001966 in forkret () at kernel/proc.c:528
  #6  0x000000008000193a in myproc () at kernel/proc.c:89
  ```
* `info locals`: `p = 0x800127c8 <proc>`
* `proc[0].chan = (void *) 0x80018210 <bcache+24>`

### ۵. نقطه توقف دقیق روی تغییر وضعیت معیوب (`wakeup`)
```gdb
break wakeup if proc[0].state == 2 && chan == proc[0].chan
continue
```
```text
Breakpoint 1, wakeup (chan=0x80018210 <bcache+24>) at kernel/proc.c:577
#0  wakeup (chan=0x80018210 <bcache+24>) at kernel/proc.c:577
#1  0x0000000080005c66 in virtio_disk_intr () at kernel/virtio_disk.c:327
#2  0x0000000080002586 in devintr () at kernel/trap.c:201
#3  0x00000000800026de in kerneltrap () at kernel/trap.c:149
#4  0x0000000080005688 in kernelvec () at kernel/kernelvec.S:38
```

| لحظه | `proc[0].pid` | `proc[0].state` | `proc[0].chan` |
| :--- | :--- | :--- | :--- |
| قبل از اجرای `wakeup()` | `1` | `SLEEPING` | `0x80018210 <bcache+24>` |
| بلافاصله بعد از `finish` | `1` | **`SLEEPING`** *(معیوب)* | **`0x0`** |

*(در اولین بررسی بدون شرط نیز `wakeup(&ticks)` از `clockintr()` دیده شد که به `proc[0]` تعلق نداشت؛ با شرط `proc[0].state == 2 && chan == proc[0].chan` دقیقاً wakeup مربوط به خواندن دیسک توسط `PID 1` گرفته شد.)*

---

## بخش پنجم: علت ریشه‌ای و ناوردای نقض‌شده هسته

* **زنجیره علت و معلول:**
  1. `PID 1` در `forkret()` برای خواندن superblock از دیسک (`fsinit` → `readsb` → `bread` → `virtio_disk_rw`) روی کانال `0x80018210 <bcache+24>` می‌خوابد (`state = SLEEPING`).
  2. وقتی عملیات دیسک تمام می‌شود، وقفه `virtio_disk_intr()` تابع `wakeup(chan)` را فراخوانی می‌کند.
  3. در نسخه معیوب `wakeup()` (`kernel/proc.c:576-589`)، کد فقط `p->chan = 0` را اجرا می‌کند و **`p->state` را از `SLEEPING` به `RUNNABLE` تغییر نمی‌دهد**.
  4. بنابراین `PID 1` با وجود دریافت wakeup و صفر شدن `chan`، برای همیشه در وضعیت `SLEEPING` می‌ماند و `scheduler()` که فقط فرآیندهای `RUNNABLE` را انتخاب می‌کند، هیچ فرآیندی برای اجرا پیدا نمی‌کند.

* **ناوردای نقض‌شده (Kernel Invariant):**
  > اگر فرآیندی در وضعیت `SLEEPING` منتظر رویدادی روی کانال `chan` باشد (`p->state == SLEEPING && p->chan == chan`)، فراخوانی `wakeup(chan)` باید هم‌زمان تحت `p->lock` کانال انتظار را پاک کرده (`p->chan = 0`) **و** وضعیت فرآیند را به `RUNNABLE` تغییر دهد. هیچ فرآیندی نباید پس از وقوع wakeup خود در وضعیت `SLEEPING` با `p->chan == 0` باقی بماند.  
  > همچنین اگر `wakeup(chan)` در پنجره میان `sleep_prepare(chan)` و `sleep()` رخ دهد (زمانی که `p->state` هنوز `RUNNING` است)، فقط `p->chan = 0` پاک می‌شود و `p->state` تغییر نمی‌کند تا `sleep()` بلافاصله برگردد.

---

## بخش ششم: اصلاح حداقلی انجام‌شده

فایل تغییرکرده: `kernel/proc.c` (`+3` lines, `git diff --check` بدون خطا):

```diff
diff --git a/kernel/proc.c b/kernel/proc.c
index d7feca2..ef1408f 100644
--- a/kernel/proc.c
+++ b/kernel/proc.c
@@ -583,6 +583,9 @@ wakeup(void *chan)
       // If the process is waiting for wakeups on this channel,
       // signal that the wakeup happened by clearing p->chan.
       p->chan = 0;
+      if (p->state == SLEEPING) {
+        p->state = RUNNABLE;
+      }
     }
     release(&p->lock);
   }
```

### دلیل حداقلی بودن اصلاح
* فقط منطق واقعی تغییر وضعیت داخل `wakeup()` اصلاح شده است.
* هیچ تستی تغییر نکرده یا دور زده نشده است.
* از هیچ `delay`، `sleep` یا تغییر زمانی دلخواه استفاده نشده است.
* هیچ `refactoring`، تغییر قالب‌بندی یا تغییری در فایل‌های دیگر و Stage 2 انجام نشده است.

---

## بخش هفتم: اعتبارسنجی بعد از اصلاح

### ۱. تأیید در GDB روی همان مسیر قبلی
```gdb
break wakeup if proc[0].state == 2 && chan == proc[0].chan
continue
```
```text
Breakpoint 1, wakeup (chan=0x80018220 <bcache+24>) at kernel/proc.c:577
#0  wakeup (chan=0x80018220 <bcache+24>) at kernel/proc.c:577
#1  0x0000000080005c76 in virtio_disk_intr () at kernel/virtio_disk.c:327
#2  0x000000008000259c in devintr () at kernel/trap.c:201
#3  0x00000000800026f4 in kerneltrap () at kernel/trap.c:149
#4  0x0000000080005698 in kernelvec () at kernel/kernelvec.S:38
```

| لحظه | `proc[0].pid` | `proc[0].state` | `proc[0].chan` |
| :--- | :--- | :--- | :--- |
| قبل از اجرای `wakeup()` | `1` | `SLEEPING` | `0x80018220 <bcache+24>` |
| بلافاصله بعد از `finish` | `1` | **`RUNNABLE`** ✅ | **`0x0`** ✅ |

### ۲. تکرار ۳ مرتبه Clean Build + Boot مستقل (`CPUS=1`)

در هر اجرا: `make clean && make TOOLPREFIX=riscv64-linux-gnu- CPUS=1 kernel/kernel fs.img` و سپس اجرای `qemu-system-riscv64 ... -smp 1 -nographic` و اجرای دستورات `echo STAGE1_SHELL_OK` و `ls` داخل Shell:

| اجرا | Build | رسیدن به Shell (`init: starting sh` / `$ `) | دستورات `echo STAGE1_SHELL_OK` و `ls` | `panic` | نتیجه |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Run #1 | OK (`rc=0`) | بله | موفق (خروجی `STAGE1_SHELL_OK` و لیست فایل‌ها چاپ شد) | ندارد | **PASS** |
| Run #2 | OK (`rc=0`) | بله | موفق (خروجی `STAGE1_SHELL_OK` و لیست فایل‌ها چاپ شد) | ندارد | **PASS** |
| Run #3 | OK (`rc=0`) | بله | موفق (خروجی `STAGE1_SHELL_OK` و لیست فایل‌ها چاپ شد) | ندارد | **PASS** |

### ۳. مقایسه قبل و بعد

| ویژگی | قبل از اصلاح (`06d8aaf`) | بعد از اصلاح (`aad9cff`) |
| :--- | :--- | :--- |
| خروجی QEMU (`CPUS=1`) | توقف پس از `xv6 kernel is booting` (`EXIT_CODE=124`) | رسیدن به `init: starting sh` و اعلان `$ ` پایدار |
| وضعیت `proc[0]` پس از `wakeup()` | `SLEEPING` با `chan = 0x0` | `RUNNABLE` با `chan = 0x0` |
| اجرای دستور در Shell | غیرممکن | موفق (`echo STAGE1_SHELL_OK`، `ls`) |
| تکرار Clean Build (۳ بار) | شکست در هر اجرا | **۳/۳ PASS** |

---

## بخش هشتم: راهنمای اسکرین‌شات‌های پیشنهادی برای PDF نهایی

برای بخش ۷ صورت پروژه (`OS_Project.pdf`) از این موارد اسکرین‌شات واقعی تهیه کنید:
1. خروجی QEMU متوقف‌شده روی `xv6 kernel is booting` (روی کامیت `06d8aaf`).
2. خروجی GDB پیش از اصلاح (`bt`، `p proc[0]` و توقف روی `wakeup()` قبل/بعد از `finish`).
3. خروجی `git show aad9cff` (تغییر ۳خطی `kernel/proc.c`).
4. خروجی GDB بعد از اصلاح (نمایش تبدیل `SLEEPING` به `RUNNABLE` پس از `finish`).
5. خروجی QEMU بعد از اصلاح (رسیدن به `$ ` و اجرای `echo` و `ls`).

---

## بخش نهم: راهنمای دقیق تحویل به نفر دوم (Stage 2)

> **وضعیت فعلی Stage 2:** هنوز **شروع نشده** و هیچ فایلی از منطق Mutex یا `mutexrace` بررسی یا اصلاح نشده است.

### ۱. شروع کار از روی شاخه صحیح
```bash
git clone https://github.com/mtaham84/OS4051_fp
cd OS4051_fp
git checkout student/team-two-stage-repair
git pull origin student/team-two-stage-repair
git log -3 --oneline --decorate
```
مطمئن شوید کامیت `aad9cff` (`repair stage 1 kernel invariant`) در تاریخچه شاخه شما وجود دارد و شاخه به Shell می‌رسد.

### ۲. بازتولید Stage 2 بدون GDB (طبق بخش ۵ صورت پروژه)
```bash
make clean
make TOOLPREFIX=riscv64-linux-gnu- CPUS=1 qemu
# At the xv6 shell:
mutexrace
```
تمام خروجی را ثبت کنید. در نسخه معیوب، هر دو فرآیند شرکت‌کننده اعلام می‌کنند وارد سناریو شده‌اند، اما هیچ‌کدام بازگشت را گزارش نمی‌دهند و نشانگر `PASS` چاپ نمی‌شود.

### ۳. ردیابی با GDB از مرز فراخوانی سیستمی
```bash
# Terminal 1
make clean
make TOOLPREFIX=riscv64-linux-gnu- CPUS=1 qemu-gdb

# Terminal 2
make -s print-gdbport
gdb-multiarch kernel/kernel
```
در GDB (پورت واقعی چاپ‌شده را جایگزین کنید):
```gdb
set pagination off
set architecture riscv:rv64
target remote :<ACTUAL_GDB_PORT>
continue
```
پس از ظاهر شدن Shell، با `Ctrl+C` متوقف کنید و نقطه توقف بگذارید:
```gdb
break sys_mutexlab
continue
```
سپس در QEMU دستور `mutexrace` را اجرا کنید و با `bt`، `list`، `step` و نقاط توقف شرطی دقیق هر دو فرآیند شرکت‌کننده را دنبال کنید تا به پرسش‌های بخش ۵ صورت پروژه پاسخ دهید:
* کدام فرآیند ابتدا پیشرفت کرد و در کجا متوقف شد؟
* کدام shared state مانع تکمیل کار فرآیند دیگر می‌شود؟
* کدام موارد ترتیب یا مالکیت نقض شده است؟
* چرا استفاده از `CPUS=1` باعث پایدار شدن این خطا می‌شود؟
* کوچک‌ترین اصلاحی که ناورداهای نقض‌شده هسته را بازیابی می‌کند چیست؟

### ۴. اصلاح، اعتبارسنجی نهایی و رگرسیون (بخش ۶ صورت پروژه)
* اصلاح حداقلی را فقط روی منطق واقعی هسته اعمال کنید (تست `mutexrace` یا کدهای deterministic setup نباید تغییر کنند و استفاده از delay/sleep ممنوع است).
* آزمون متمرکز:
  ```bash
  make clean
  make TOOLPREFIX=riscv64-linux-gnu- CPUS=1 qemu
  # At the xv6 shell:
  mutexrace
  ```
  شرط موفقیت: چاپ خط بازگشت برای هر دو شرکت‌کننده با مقادیر `visit` برابر `1` و `2` (به هر ترتیبی) و در نهایت `mutexrace: PASS`.
* بررسی رگرسیون (در صورت نیاز):
  ```text
  # At the xv6 shell:
  usertests
  ```

### ۵. Commit جداگانه مرحله ۲ (هشدار بسیار مهم)
* **از `git add -A` یا `git add .` استفاده نکنید** (به‌خاطر فایل‌های تولیدی Build که از کامیت اولیه `3516564` track شده‌اند).
* فقط فایل‌های سورس اصلاح‌شده Stage 2 را صریحاً Stage کنید:
  ```bash
  git diff --stat -- '*.c' '*.h' '*.S'
  git diff --check -- '*.c' '*.h' '*.S'
  git add <only-stage2-source-files>
  git commit -m "<focused stage 2 commit message>"
  git push origin student/team-two-stage-repair
  ```
* مطمئن شوید **Stage 1 (`aad9cff`) و Stage 2 در دو کامیت جداگانه** باقی می‌مانند.

### ۶. تحویل به نفر سوم (گزارش نهایی تیم)
نفر سوم باید شواهد Stage 1 (همین فایل `STAGE1_REPORT.md`)، شواهد Stage 2 (مشابه ساختار بخش‌های ۳ تا ۷ همین سند + نتیجه `mutexrace: PASS` و `usertests`) و الزامات تکمیلی صفحه ۱ صورت پروژه (`OS_Project.pdf`) را در فایل نهایی `OSProj_Student1ID_Student2ID_Student3ID.pdf` جمع‌بندی و در کوئرا ارسال کند.
