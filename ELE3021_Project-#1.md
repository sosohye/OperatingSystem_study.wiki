# Implement simple scheduler(MLFQ) on xv6

xv6는 라운드 로빈 알고리즘을 기반으로한 간단한 스케쥴러를 사용합니다. 이 프로젝트에서는 Multi Level Feedback Queue(MLFQ)를 기반으로한 새로운 스케쥴러를 xv6에 구현하는 것을 목표로 합니다. 이러한 과정에서 알고리즘을 디자인하고 xv6에 적용하고 테스트 해보고자 합니다.

# Design

## Multi-Level Feedback Queue(MLFQ)

- 3-level feedback queue
- (time quantum of n_th level queue) = 2 * n + 4 (ticks = 10ms)
- 
- 

# Implement

- mlfq.c
- trap.c
- proc.h
- param.h

- proc.c에 구현된 yield()와 proc.c에 직접 구현한 setPriority() system call의 Wrapper를 sysproc.c의 구현

- 나머지 system call과 그에 맞는 Wrapper는 mlfq.c에 구현
- syscall.c, syscall.h, user.h, usys.S에 구현한 system call 추가

- defs.h에 새롭게 정의한 함수 명시
- Makefile에 mlfq.c 컴파일 추가

# Result

# Trouble shooting