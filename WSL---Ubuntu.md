This page explains how to install and run Sigma CP-V on simh using [WSL](https://learn.microsoft.com/en-us/windows/wsl/install)/Ubuntu.

1. Build simh for sigma

```
$ git clone https://github.com/simh/simh.git
$ cd simh
$ make sigma
```

2. Boot from tape

```
$ bin/sigma
...
sim> boot mt0

ENTER ANY OF:
I=TTY I/O
P=LP OUTPUT
F=TAPE FILES
T=TAPE PATCHES
C=CARD PATCHES
D=XDELTA
FTPI
C/LL/DC ASSIGN OK (YES/NO) YES

...

SET SENSE SWITCHES AND TYPE N/L
SSW1 => CHECKWRITE DISC WRITES
SSW2 => NO AUTOMATIC LOGON/LOGOFF
SSW3 => OPERATOR RECOVERY ON DISC BOOT
SSW4 => SYSTEM SECURITY CHECKING
<newline>
...

4:
4: *** NOTHING PARTITIONED
4:  1
8:             GJOB 9DIAG,:SYS ERR
6:             ONLINE =   0
6:             BATCH  =   8
6:             SAT, ^^,' C0F
6:             GRANULES =  37266
6:             SYMBIONT =  15390
6:             ALDATA DA =XXXXXX
6:             MEM SIZE  =  128K
6:             UPTIME = 0:00:01:04
```

3. Delete :USERS before login. Enter ctrl-p to get console attention (! prompt):

ctrl-p
```
!GJOB PCL

17:             PCL HERE
COPY :USERS ON :USERSSV
DEL :USERS

20:25
17:             .. 1 FILES DELETED, 3 GRANULES
END
```

4. Enable user logon

ctrl-p
```
!ON 107
```

5. Logon

[Putty](https://www.putty.org/) can be used as a telnet client for user logon. Connect to localhost port 4000. Do not connect to line 0. If connection is made to line 0, duplicate the connection to connect to a different line.

Send break to get LOGON attention. Right-click | Special Command | Break

Logon with :SYS,LBE

6. Shutdown.

It is best to properly shut down CP-V and exit simh properly to avoid system corruption. In the operators console (simh window):

ctrl-p
```
!ZAP
```