

1. 다음과 같이 플래그를 지정하고 프로그램을 실행시키시오: ./process-run.py -l 5:100, 5:100 
CPU 이용률은 얼마가 되어야 하는가 (예, CPU가 사용 중인 시간의 퍼센트?) 
그러한 이용률을 예측한 이유는 무엇인가? -c 플래그를 지정하여 예측이 맞는지 확인하시오.
### ⚙️ 설정
- 프로세스 1 (P0): CPU만 사용하는 5개의 명령어
- 프로세스 2 (P1): CPU만 사용하는 5개의 명령어

### 📌 예측
- 두 프로세스 모두 CPU만 사용 → CPU가 항상 바쁨
- 총 실행 시간: **10 time unit**
- CPU 이용률: **100%**

### 🖥️ 실행 결과
- 한 프로세스의 CPU작업 종료될 때까지 다른 프로세스는 대기상태에 있음 
```
>> python3 process-run.py -l 5:100,5:100 -c -p
Time        PID: 0        PID: 1           CPU           IOs
1        RUN:cpu         READY             1          
2        RUN:cpu         READY             1          
3        RUN:cpu         READY             1          
4        RUN:cpu         READY             1          
5        RUN:cpu         READY             1          
6           DONE       RUN:cpu             1          
7           DONE       RUN:cpu             1          
8           DONE       RUN:cpu             1          
9           DONE       RUN:cpu             1          
10           DONE       RUN:cpu             1

Stats: Total Time 10
Stats: CPU Busy 10 (100.00%)
Stats: IO Busy  0 (0.00%)
```
2. 이제 다음과 같이 플래그를 지정하고 실행시키시오 : ./process-run.py -l 4:100, 1:0
이 플래그는 4발의 명령어를 실행하고 모두 CPU만 사용하는 하나의 프로세스와 오직 입출력을 요청하고 완료되기를 기다리는 하나의 프로세스를 명시한다.
두 프로세스가 모두 종료되는 데 얼마의 시간이 걸리는가? -c 플래그를 사용하여 예측한 것이 맞는지 확인하시오.
 
### ⚙️ 설정
- 프로세스 1 (P0): CPU만 사용하는 4개의 명령어
- 프로세스 2 (P1): IO만 사용하는 1개의 명령어 (기본 IO 시간 5 unit)

### 📌 예측
- P0: CPU 작업을 실행하는  **4 time unit**
- P1: CPU가 IO작업을 요청하는데 1 time + IO default 5 time + CPU가 IO작업완료를 처리하는 1 time =  **7 time unit**
- 총 실행 시간 : **11 time unit**

### 🖥️ 실행 결과
- 먼저 실행된 프로세스의 CPU작업이 종료된 후 다른 프로세스의 I/O 작업이 실행될 수 있음
```
>> python3 process-run.py -l 4:100,1:0 -c -p  
Time        PID: 0        PID: 1           CPU           IOs
  1        RUN:cpu         READY             1          
  2        RUN:cpu         READY             1          
  3        RUN:cpu         READY             1          
  4        RUN:cpu         READY             1          
  5           DONE        RUN:io             1          
  6           DONE       BLOCKED                           1
  7           DONE       BLOCKED                           1
  8           DONE       BLOCKED                           1
  9           DONE       BLOCKED                           1
 10           DONE       BLOCKED                           1
 11*          DONE   RUN:io_done             1          

Stats: Total Time 11
Stats: CPU Busy 6 (54.55%)
Stats: IO Busy  5 (45.45%)
```
3. 옵션으로 지정된 프로세스의 순서를 바꾸시오 : ./process-run.py -l 1:0, 4:100. 
이제 어떤 결과가 나오는가? 실행 순서를 교환하는 것은 중요한가? 이유는 무엇인가? (언제나처럼 -c 플래그를 사용하여 예측이 맞는지 확인하시오.)

### ⚙️ 설정
- 프로세스 1 (P0): IO만 사용하는 1개의 명령어 (기본 IO 시간 5 unit)
- 프로세스 2 (P1): CPU만 사용하는 4개의 명령어

### 📌 예측
- P0: IO 작업 요청 1 time
- P1: CPU 실행 4 time unit
- P0: IO 대기 1 time + CPU 완료처리 1 time
- 총 실행 시간 : 7 time unit

### 🖥️ 실행 결과
- CPU보다 I/O 작업이 먼저 수행되면, 대기상태가 되었을 때 다른 프로세스의 CPU 작업이 동시에 실행되면서
CPU의 유휴시간을 줄일 수 있다.
```
>> python3 process-run.py -l 1:0,4:100 -c -p
Time        PID: 0        PID: 1           CPU           IOs
1         RUN:io         READY             1          
2        BLOCKED       RUN:cpu             1             1
3        BLOCKED       RUN:cpu             1             1
4        BLOCKED       RUN:cpu             1             1
5        BLOCKED       RUN:cpu             1             1
6        BLOCKED          DONE                           1
7*   RUN:io_done          DONE             1

Stats: Total Time 7
Stats: CPU Busy 6 (85.71%)
Stats: IO Busy  5 (71.43%)
```
4. 자, 다른 플래그에 대해서도 알아보자. 
중요한 플래그 중 하나는 -S로서 프로세스가 입출력을 요청했을 때 시스템이 어떻게 반응하는지를 결정한다. 
이 플래그가 SWITCH_ON_END로 지정되면 시스템은 요청 프로세스가 입출력을 하는 동안 다른 프로세스로 전환하지 않고 대신 요청 프로세스가 종료될 때까지 기다린다. 
입출력만 수행하는 프로세스와 CPU 작업만 하는 프로세스 두 개를 실행시키면 어떤 결과가 발생하는가?
(-l 1:0,4:100 -c -S SWITCH_ON_END)

### ⚙️ 설정
- 프로세스 중간에 인터럽트하지 않고 시작된 프로세스가 종료될 때까지 무조건 대기
- 프로세스 1 (P0): IO만 사용하는 1개의 명령어 (기본 IO 시간 5 unit)
- 프로세스 2 (P1): CPU만 사용하는 4개의 명령어

### 📌 예측
- P0: io 요청(1) + io수행(5) + io 종료(1) = 7 
- P1: 4 time unit
- 총 실행 시간 : 11 time unit

### 🖥️ 실행 결과
- 작업이 종료된 경우에만 다른 프로세스가 CPU의 점유가 가능해진다면 I/O 대기상태에서 CPU가 유휴상태가 되어 작업 완료시간이 길어진다.
```
>> python3 process-run.py -l 1:0,4:200 -c -S SWITCH_ON_END
Time        PID: 0        PID: 1           CPU           IOs
  1         RUN:io         READY             1          
  2        BLOCKED         READY                           1
  3        BLOCKED         READY                           1
  4        BLOCKED         READY                           1
  5        BLOCKED         READY                           1
  6        BLOCKED         READY                           1
  7*   RUN:io_done         READY             1          
  8           DONE       RUN:cpu             1          
  9           DONE       RUN:cpu             1          
 10           DONE       RUN:cpu             1          
 11           DONE       RUN:cpu             1   

Stats: Total Time 11
Stats: CPU Busy 6 (54.55%)
Stats: IO Busy  5 (45.45%)
```

5. 이번에는 프로세스가 입출력을 기다릴 때마다 다른 프로세스로 전환하도록 플래그를
   지정하여 같은 프로세스를 실행시켜 보자 (-l 1:0,4:100 -c -S SWITCH_ON_IO).
   이제 어떤 결과가 발생하는가? -c를 사용하여 예측이 맞는지 확인하시오.

### ⚙️ 설정
- 프로세스 1 (P0): IO만 사용하는 1개의 명령어 (기본 IO 시간 5 unit)
- 프로세스 2 (P1): CPU만 사용하는 4개의 명령어

### 📌 예측
- P0: io 요청(1)
- P1: cpu(4)
- P0: io 대기(1) + io 종료(1)
- 총 실행 시간 : 7 time unit

### 🖥️ 실행 결과
- I/O 대기상태가 되면 다른 프로세스가 CPU를 점유하여 실행할 수 있어 총 완료 시간을 줄일 수 있다. 
```
>> python3 process-run.py -l 1:0,4:200 -c -S SWITCH_ON_IO -p
Time        PID: 0        PID: 1           CPU           IOs
  1         RUN:io         READY             1          
  2        BLOCKED       RUN:cpu             1             1
  3        BLOCKED       RUN:cpu             1             1
  4        BLOCKED       RUN:cpu             1             1
  5        BLOCKED       RUN:cpu             1             1
  6        BLOCKED          DONE                           1
  7*   RUN:io_done          DONE             1          

Stats: Total Time 7
Stats: CPU Busy 6 (85.71%)
Stats: IO Busy  5 (71.43%)
```
6. 또 다른 중요한 행동은 입출력이 완료되었을 때 무었을 하느냐이다. 
-I IO_RUN_LATER 가 지정되면 입출력이 완료되었을 때 입출력을 요청한 프로세스가 바로 실행될 필요가 없다. 
완료 시점에 실행 중이던 프로세스가 계속 실행된다. 다음과 같은 조합의 프로세스를 실행시키면 무슨 결과가 나오는가? 
(./process-run.py -l 3:0, 5:100, 5:100, 5:100 -S SWITCH_ON_IO -I IO_RUN_LATER -c -p) 
시스템 자원은 효과적으로 활용되는가?

### ⚙️ 설정
- 프로세스 1 (P0): IO만 사용하는 3개의 명령어 (기본 IO 시간 5 unit)
- 프로세스 2 (P1): CPU만 사용하는 5개의 명령어
- 프로세스 3 (P2): CPU만 사용하는 5개의 명령어
- 프로세스 4 (P3): CPU만 사용하는 5개의 명령어
### 📌 예측
- P0: io 요청(1)
- P1: cpu(5)
- P2: cpu(5)
- P3: cpu(5)
- P0: io 종료(1)
- P0 : io 명령요청(1) + 수행(5) + 종료(1) = 7
- P0 : io 명령요청(1) + 수행(5) + 종료(1) = 7
- 총 실행 시간 : 31 time unit

### 🖥️ 실행 결과
- I/O 나중 실행 옵션은 I/O 장치 이용 명령을 계속 미루고 마지막에 실행하면서 I/O 대기시간동안 다른 프로세스 작업을 동시에 진행하는 효과를 누리기 어렵다.
- -S SWITCH_ON_IO -I IO_RUN_IMMEDIATE 옵션을 함께 활용하면 총 소요시간을 21로 줄이고, CPU를 100%,I/O는 71.43%로 활용할 수 있다.
```
>> python3 process-run.py -l 3:0,5:100,5:100,5:100 -S SWITCH_ON_IO -I IO_RUN_LATER -c -p 
Time        PID: 0        PID: 1        PID: 2        PID: 3           CPU           IOs
  1         RUN:io         READY         READY         READY             1          
  2        BLOCKED       RUN:cpu         READY         READY             1             1
  3        BLOCKED       RUN:cpu         READY         READY             1             1
  4        BLOCKED       RUN:cpu         READY         READY             1             1
  5        BLOCKED       RUN:cpu         READY         READY             1             1
  6        BLOCKED       RUN:cpu         READY         READY             1             1
  7*         READY          DONE       RUN:cpu         READY             1          
  8          READY          DONE       RUN:cpu         READY             1          
  9          READY          DONE       RUN:cpu         READY             1          
 10          READY          DONE       RUN:cpu         READY             1          
 11          READY          DONE       RUN:cpu         READY             1          
 12          READY          DONE          DONE       RUN:cpu             1          
 13          READY          DONE          DONE       RUN:cpu             1          
 14          READY          DONE          DONE       RUN:cpu             1          
 15          READY          DONE          DONE       RUN:cpu             1          
 16          READY          DONE          DONE       RUN:cpu             1          
 17    RUN:io_done          DONE          DONE          DONE             1          
 18         RUN:io          DONE          DONE          DONE             1          
 19        BLOCKED          DONE          DONE          DONE                           1
 20        BLOCKED          DONE          DONE          DONE                           1
 21        BLOCKED          DONE          DONE          DONE                           1
 22        BLOCKED          DONE          DONE          DONE                           1
 23        BLOCKED          DONE          DONE          DONE                           1
 24*   RUN:io_done          DONE          DONE          DONE             1          
 25         RUN:io          DONE          DONE          DONE             1          
 26        BLOCKED          DONE          DONE          DONE                           1
 27        BLOCKED          DONE          DONE          DONE                           1
 28        BLOCKED          DONE          DONE          DONE                           1
 29        BLOCKED          DONE          DONE          DONE                           1
 30        BLOCKED          DONE          DONE          DONE                           1
 31*   RUN:io_done          DONE          DONE          DONE             1          

Stats: Total Time 31
Stats: CPU Busy 21 (67.74%)
Stats: IO Busy  15 (48.39%)
```
7. 같은 프로세스 조합을 실행시킬 때 -I IO_RUN_IMMEDIATE 를 지정하고 실행시키시오. 
이 플래그는 입출력이 완료되었을 때 요청 프로세스가 곧바로 실행되는 동작을 의미한다. 
이 동작은 어떤 결과를 만들어 내는가? 방금 입출력을 완료한 프로세스를 다시 실행시키는 것이 좋은 생각일 수 있는 이유는 무엇인가?

### ⚙️ 설정
- 프로세스 1 (P0): IO만 사용하는 1개의 명령어 (기본 IO 시간 5 unit)
- 프로세스 2 (P1): CPU만 사용하는 4개의 명령어

### 📌 예측
- P0: io요청(1)
- P1: cpu(5)
- P0: io종료(1) 
- p0: io요청(1)
- P2: cpu(5)
- P0: io종료(1)
- p0: io요청(1)
- P3: cpu(5)
- P0: io종료(1)
- 총 실행 시간 : 21 time unit

### 방금 입출력을 완료한 프로세스를 다시 실행시키는 것이 좋은 생각일 수 있는 이유는 무엇인가?
cpu 수행작업과 동시에 io 작업을 수행하면 io로 cpu가 blocking 되는 시간을 줄일 수 있다.

### 🖥️ 실행 결과
```
>> python3 process-run.py -l 3:0,5:100,5:100,5:100 -S SWITCH_ON_IO -I IO_RUN_IMMEDIATE -c -p
Time        PID: 0        PID: 1        PID: 2        PID: 3           CPU           IOs
  1         RUN:io         READY         READY         READY             1          
  2        BLOCKED       RUN:cpu         READY         READY             1             1
  3        BLOCKED       RUN:cpu         READY         READY             1             1
  4        BLOCKED       RUN:cpu         READY         READY             1             1
  5        BLOCKED       RUN:cpu         READY         READY             1             1
  6        BLOCKED       RUN:cpu         READY         READY             1             1
  7*   RUN:io_done          DONE         READY         READY             1          
  8         RUN:io          DONE         READY         READY             1          
  9        BLOCKED          DONE       RUN:cpu         READY             1             1
 10        BLOCKED          DONE       RUN:cpu         READY             1             1
 11        BLOCKED          DONE       RUN:cpu         READY             1             1
 12        BLOCKED          DONE       RUN:cpu         READY             1             1
 13        BLOCKED          DONE       RUN:cpu         READY             1             1
 14*   RUN:io_done          DONE          DONE         READY             1          
 15         RUN:io          DONE          DONE         READY             1          
 16        BLOCKED          DONE          DONE       RUN:cpu             1             1
 17        BLOCKED          DONE          DONE       RUN:cpu             1             1
 18        BLOCKED          DONE          DONE       RUN:cpu             1             1
 19        BLOCKED          DONE          DONE       RUN:cpu             1             1
 20        BLOCKED          DONE          DONE       RUN:cpu             1             1
 21*   RUN:io_done          DONE          DONE          DONE             1          

Stats: Total Time 21
Stats: CPU Busy 21 (100.00%)
Stats: IO Busy  15 (71.43%)
```
8. 이제 다음과 같이 무작위로 생성된 프로세스를 실행시켜 보자. 
예를 들면, -s 1 -l 3:50,3:50, -s 2 -l 3:50,3:50, -s 3 -l 3:50,3:50 
어떤 양상을 보일지 예측할 수 있는지 생각해 보시오. 
-I IO_RUN_IMMEDIATE를 지정했을 때와 -I IO_RUN_LATER를 지정했을 때 어떤 결과가 나오는가? 
-S SWITCH_ON_IO 대 -S SWITCH_ON_END의 경우에는 어떤 결과가 나오는가?

- 설명: 3:50 에서 3개의 명령이 실행될 때  
50%의 확률로 cpu혹은 i/o 작업이 수행되는데 -s 로 지정된 난수에 의해 어떤 작업이 수행될 지 결정됨

### ⚙️ 설정
- 프로세스 1 (P0): IO와 CPU를 50%확률로 실행하는 3개의 명령어 (기본 IO 시간 5 unit)
- 프로세스 2 (P1): IO와 CPU를 50%확률로 실행하는 3개의 명령어 


### 🖥️ 실행 결과
- 난수 1인 경우 : CPU 4 , I/O 2 
  - Total Time 15, CPU 53.33%, I/O 66.67%
- 닌수 2인 경우 : CPU 2 , I/O 4
  - Total Time 16, CPU 62.50%, I/O 87.50% 
- 닌수 3인 경우 : CPU 3 , I/O 3
  - Total Time 18, CPU 50.00%, I/O 61.11%
  - Total Time 17, CPU 52.94%, I/O 64.71% (-I IO_RUN_IMMEDIATE )
 
- -S SWITCH_ON_END 조건은 항상 작업 완료시간에 불리하게 작용함
- -I IO_RUN_IMMEDIATE 조건은 I/O와 CPU 작업이 겹치는 경우가 많을 경우 총 완료시간을 단축한다. 

----
- 난수 1인 경우 
   - PID0: [CPU I/O I/O]
   - PID1: [CPU CPU CPU]
```
>>  python3 process-run.py -s 1 -l 3:50,3:50 -c -p                                      
Time        PID: 0        PID: 1           CPU           IOs
  1        RUN:cpu         READY             1          
  2         RUN:io         READY             1          
  3        BLOCKED       RUN:cpu             1             1
  4        BLOCKED       RUN:cpu             1             1
  5        BLOCKED       RUN:cpu             1             1
  6        BLOCKED          DONE                           1
  7        BLOCKED          DONE                           1
  8*   RUN:io_done          DONE             1          
  9         RUN:io          DONE             1          
 10        BLOCKED          DONE                           1
 11        BLOCKED          DONE                           1
 12        BLOCKED          DONE                           1
 13        BLOCKED          DONE                           1
 14        BLOCKED          DONE                           1
 15*   RUN:io_done          DONE             1          

Stats: Total Time 15
Stats: CPU Busy 8 (53.33%)
Stats: IO Busy  10 (66.67%)
```
- -I IO_RUN_IMMEDIATE : 위와 동일
- -I IO_RUN_LATER : 위와 동일
- -S SWITCH_ON_IO : 위와 동일
- -S SWITCH_ON_END : I/O 작업이 모두 종료될 때까지 대기해 더 오랜 시간 소요됨
```
>>  python3 process-run.py -s 1 -l 3:50,3:50 -S SWITCH_ON_END -c -p       
Time        PID: 0        PID: 1           CPU           IOs
  1        RUN:cpu         READY             1          
  2         RUN:io         READY             1          
  3        BLOCKED         READY                           1
  4        BLOCKED         READY                           1
  5        BLOCKED         READY                           1
  6        BLOCKED         READY                           1
  7        BLOCKED         READY                           1
  8*   RUN:io_done         READY             1          
  9         RUN:io         READY             1          
 10        BLOCKED         READY                           1
 11        BLOCKED         READY                           1
 12        BLOCKED         READY                           1
 13        BLOCKED         READY                           1
 14        BLOCKED         READY                           1
 15*   RUN:io_done         READY             1          
 16           DONE       RUN:cpu             1          
 17           DONE       RUN:cpu             1          
 18           DONE       RUN:cpu             1          

Stats: Total Time 18
Stats: CPU Busy 8 (44.44%)
Stats: IO Busy  10 (55.56%)
```
----
- 닌수 2인 경우 
   - PID0: [I/O I/O CPU]
   - PID1: [CPU I/O I/O]
```
python3 process-run.py -s 2 -l 3:50,3:50 -c -p
Time        PID: 0        PID: 1           CPU           IOs
  1         RUN:io         READY             1          
  2        BLOCKED       RUN:cpu             1             1
  3        BLOCKED        RUN:io             1             1
  4        BLOCKED       BLOCKED                           2
  5        BLOCKED       BLOCKED                           2
  6        BLOCKED       BLOCKED                           2
  7*   RUN:io_done       BLOCKED             1             1
  8         RUN:io       BLOCKED             1             1
  9*       BLOCKED   RUN:io_done             1             1
 10        BLOCKED        RUN:io             1             1
 11        BLOCKED       BLOCKED                           2
 12        BLOCKED       BLOCKED                           2
 13        BLOCKED       BLOCKED                           2
 14*   RUN:io_done       BLOCKED             1             1
 15        RUN:cpu       BLOCKED             1             1
 16*          DONE   RUN:io_done             1          

Stats: Total Time 16
Stats: CPU Busy 10 (62.50%)
Stats: IO Busy  14 (87.50%)
```
- -I IO_RUN_IMMEDIATE : 위와 동일
- -I IO_RUN_LATER : 위와 동일
- -S SWITCH_ON_IO : 위와 동일
- -S SWITCH_ON_END : I/O 작업이 모두 종료될 때까지 대기해 더 오랜 시간 소요됨
``` 
>> python3 process-run.py -s 2 -l 3:50,3:50 -S SWITCH_ON_END -c -p
Time        PID: 0        PID: 1           CPU           IOs
  1         RUN:io         READY             1          
  2        BLOCKED         READY                           1
  3        BLOCKED         READY                           1
  4        BLOCKED         READY                           1
  5        BLOCKED         READY                           1
  6        BLOCKED         READY                           1
  7*   RUN:io_done         READY             1          
  8         RUN:io         READY             1          
  9        BLOCKED         READY                           1
 10        BLOCKED         READY                           1
 11        BLOCKED         READY                           1
 12        BLOCKED         READY                           1
 13        BLOCKED         READY                           1
 14*   RUN:io_done         READY             1          
 15        RUN:cpu         READY             1          
 16           DONE       RUN:cpu             1          
 17           DONE        RUN:io             1          
 18           DONE       BLOCKED                           1
 19           DONE       BLOCKED                           1
 20           DONE       BLOCKED                           1
 21           DONE       BLOCKED                           1
 22           DONE       BLOCKED                           1
 23*          DONE   RUN:io_done             1          
 24           DONE        RUN:io             1          
 25           DONE       BLOCKED                           1
 26           DONE       BLOCKED                           1
 27           DONE       BLOCKED                           1
 28           DONE       BLOCKED                           1
 29           DONE       BLOCKED                           1
 30*          DONE   RUN:io_done             1          

Stats: Total Time 30
Stats: CPU Busy 10 (33.33%)
Stats: IO Busy  20 (66.67%)
```
----
- 난수 3인 경우 
   - PID0: [CPU I/O CPU]
   - PID1: [I/O I/O CPU]
```
>> python3 process-run.py -s 3 -l 3:50,3:50 -c -p
Time        PID: 0        PID: 1           CPU           IOs
  1        RUN:cpu         READY             1          
  2         RUN:io         READY             1          
  3        BLOCKED        RUN:io             1             1
  4        BLOCKED       BLOCKED                           2
  5        BLOCKED       BLOCKED                           2
  6        BLOCKED       BLOCKED                           2
  7        BLOCKED       BLOCKED                           2
  8*   RUN:io_done       BLOCKED             1             1
  9*       RUN:cpu         READY             1          
 10           DONE   RUN:io_done             1          
 11           DONE        RUN:io             1          
 12           DONE       BLOCKED                           1
 13           DONE       BLOCKED                           1
 14           DONE       BLOCKED                           1
 15           DONE       BLOCKED                           1
 16           DONE       BLOCKED                           1
 17*          DONE   RUN:io_done             1          
 18           DONE       RUN:cpu             1          

Stats: Total Time 18
Stats: CPU Busy 9 (50.00%)
Stats: IO Busy  11 (61.11%)
```
- -I IO_RUN_IMMEDIATE : CPU, I/O 작업 비율이 올라가고 시간이 단축됨
- -I IO_RUN_LATER : 위와 동일
- -S SWITCH_ON_IO : 위와 동일
- -S SWITCH_ON_END : I/O 작업이 모두 종료될 때까지 대기해 더 오랜 시간 소요됨
```
 python3 process-run.py -s 3 -l 3:50,3:50 -I IO_RUN_IMMEDIATE -c -p
Time        PID: 0        PID: 1           CPU           IOs
  1        RUN:cpu         READY             1          
  2         RUN:io         READY             1          
  3        BLOCKED        RUN:io             1             1
  4        BLOCKED       BLOCKED                           2
  5        BLOCKED       BLOCKED                           2
  6        BLOCKED       BLOCKED                           2
  7        BLOCKED       BLOCKED                           2
  8*   RUN:io_done       BLOCKED             1             1
  9*         READY   RUN:io_done             1          
 10          READY        RUN:io             1          
 11        RUN:cpu       BLOCKED             1             1
 12           DONE       BLOCKED                           1
 13           DONE       BLOCKED                           1
 14           DONE       BLOCKED                           1
 15           DONE       BLOCKED                           1
 16*          DONE   RUN:io_done             1          
 17           DONE       RUN:cpu             1          

Stats: Total Time 17
Stats: CPU Busy 9 (52.94%)
Stats: IO Busy  11 (64.71%)
```

```
>> python3 process-run.py -s 3 -l 3:50,3:50 -S SWITCH_ON_END -c -p 
Time        PID: 0        PID: 1           CPU           IOs
  1        RUN:cpu         READY             1          
  2         RUN:io         READY             1          
  3        BLOCKED         READY                           1
  4        BLOCKED         READY                           1
  5        BLOCKED         READY                           1
  6        BLOCKED         READY                           1
  7        BLOCKED         READY                           1
  8*   RUN:io_done         READY             1          
  9        RUN:cpu         READY             1          
 10           DONE        RUN:io             1          
 11           DONE       BLOCKED                           1
 12           DONE       BLOCKED                           1
 13           DONE       BLOCKED                           1
 14           DONE       BLOCKED                           1
 15           DONE       BLOCKED                           1
 16*          DONE   RUN:io_done             1          
 17           DONE        RUN:io             1          
 18           DONE       BLOCKED                           1
 19           DONE       BLOCKED                           1
 20           DONE       BLOCKED                           1
 21           DONE       BLOCKED                           1
 22           DONE       BLOCKED                           1
 23*          DONE   RUN:io_done             1          
 24           DONE       RUN:cpu             1          

Stats: Total Time 24
Stats: CPU Busy 9 (37.50%)
Stats: IO Busy  15 (62.50%)
```