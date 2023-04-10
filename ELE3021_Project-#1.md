# Implement simple scheduler(MLFQ) on xv6

xv6는 라운드 로빈 알고리즘을 기반으로한 간단한 스케쥴러를 사용합니다. 이 프로젝트에서는 Multi Level Feedback Queue(MLFQ)를 기반으로한 새로운 스케쥴러를 xv6에 구현하는 것을 목표로 합니다. 이러한 과정에서 알고리즘을 디자인하고 xv6에 적용하고 테스트 해보고자 합니다.

# Design

## Multi-Level Feedback Queue(MLFQ)

- 3-level feedback queue
- (time quantum of n_th level queue) = 2 * n + 4 (ticks = 10ms)
- Process can check the level(0, 1 or 2) of queue by invoking system call getLevel()
- 

# Implement

- proc.h 의 Per-process state에 Priority level(0~2)을 의미하는 int형 변수 level 추가
- 

# Result

# Trouble shooting