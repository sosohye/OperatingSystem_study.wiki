# Implement simple scheduler(MLFQ) on xv6

xv6는 라운드 로빈 알고리즘을 기반으로한 간단한 스케쥴러를 사용합니다. 이 프로젝트에서는 Multi Level Feedback Queue(MLFQ)를 기반으로한 새로운 스케쥴러를 xv6에 구현하는 것을 목표로 합니다. 이러한 과정에서 알고리즘을 디자인하고 xv6에 적용하고 테스트 해보고자 합니다.

# Design

## Multi-Level Feedback Queue(MLFQ)

#### proc.h: Struct of CPU, context, process + State of process
- 3-level feedback queue로 구성되며, L0, L1 큐는 프로세스의 주소를 가지는 원형 큐로, L2 큐는 heap을 이용한 priority queue로 구상하였다.
- priority boosting timing을 확인할 Global tick을 기록하는 변수를 포함하고, 각 레벨의 큐가 비었는지 나타내는 flags를 포함하여 어느 레벨의 큐에 있는 프로세스를 스케쥴링 해야하는지 빠르게 확인할 수 있는 MLFQ 구조체를 추가하였다.
- Per-process state에 1.(MLFQ에 scheduling 되었는지 확인할 flag) 2.(queue의 level), 3.(L2 queue에서의 priority), 4.(실행된 시간)를 선언함으로 MLFQ에 스케쥴링된 프로세스가 가지고 있어야할 정보들을 추가한다.

#### mlfq.c: New functions for MLFQ
- queue, pq의 기능을 하는 L0, L1, L2 구현을 위한 enqueue, dequeue, 스케쥴러가 mlfq에서 다음에 스케쥴 되어야하는 프로세스를 찾는 find_proc_mlfq, 우선순위 부스팅 작동 함수 priorityBoost, 그리고 system call들 getLevel, schedulerLock, schedulerUnlock

#### proc.c: Process related system calls + Process Management(ptable, scheduler)
- setPriority system call
- yield시에 enqueue 추가
- scheduler에서 다음 프로세스를 찾는 과정을 ptable 순회에서 find_proc_mlfq로 변경

#### trap.c: Interrupt(IDT) and Trap 
- (time quantum of n_th level queue) = 2 * n + 4 (ticks = 10ms)
- 기존에는 Timer Interrupt가 발생하면 항상 yield()하여 Round-Robin 방식으로 작동하였는데 현재 프로세스의 실행된 시간을 보고 큐의 레벨과 우선순위를 바꾸거나 Global tick을 보고 priority boosting을 하는 방식으로 변경
- IDT와 인터럽트 핸들러에 새 인터럽트 추가

# Implement

## Scheduler

## System calls
- proc.c에 구현된 yield()와 proc.c에 직접 구현한 setPriority() system call의 Wrapper를 sysproc.c의 구현
- 나머지 system call과 그에 맞는 Wrapper는 mlfq.c에 구현
- syscall.c, syscall.h, user.h, usys.S에 구현한 system call 추가

## etc.
- defs.h에 새롭게 정의한 함수 명시
- Makefile에 mlfq.c 컴파일 추가

# Result

# Trouble shooting