# 1. 디자인 방향
 
_____________________________________________________
우선, mlfq의 2차원 배열을 만들어서 만들어지는 프로세스의 주소값을 위치에 맞게 넣어 줄 것이다. 또한, 스케줄 함수에서 priority boosting과 프로세스의 레벨을 내려주는 과정을 해 줄 것이다. 기본적으로 계속 앞으로 밀착 해 가면서 mlfq 배열에 빈칸이 없도록 만들 것이다.


# 2. 함수 5개의 시스템콜 등록


_____________________________________________________
## syscall.h

<img width="276" alt="image" src="https://user-images.githubusercontent.com/122242217/231449410-af92a89a-8450-4ee9-832b-80bf198153d5.png">

시스템콜 번호를 부여해준다.

_____________________________________________________
## defs.h

<img width="276" alt="image" src="https://user-images.githubusercontent.com/122242217/231451695-07fd2e9c-5258-48c3-b111-136108b88d71.png">

함수선언을 해준다.
_____________________________________________________
## user.h

<img width="276" alt="image" src="https://user-images.githubusercontent.com/122242217/231450165-f1f556e7-689d-4ae2-b3a1-17c3064236d7.png">

함수를 선언해 준다.
_____________________________________________________
## proc.c
구체적 함수를 구현해 준다.
_____________________________________________________
## sysproc.c

<img width="346" alt="image" src="https://user-images.githubusercontent.com/122242217/231448384-71f1a353-be41-4646-86ed-476f058c485a.png">
<img width="346" alt="image" src="https://user-images.githubusercontent.com/122242217/231448436-e3d9e11f-6f6c-4c63-b516-359ea5de77c2.png">

위와 같이 wrapper function을 만들어준다. 함수 안에서 argint()함수는 인자를 받아오는 함수이다.

_____________________________________________________
## usys.S

<img width="276" alt="image" src="https://user-images.githubusercontent.com/122242217/231452876-63fa0218-5a70-4d05-b6d9-031bdd9a5c99.png">

유저 라이브러리에 들어가는 함수 선언해 준다.

_____________________________________________________
## syscall.c

<img width="309" alt="image" src="https://user-images.githubusercontent.com/122242217/231453060-0e531059-211a-41ea-b0e8-6b5ebb250a58.png">

<img width="394" alt="image" src="https://user-images.githubusercontent.com/122242217/231453095-683f1680-d3a1-4323-b70e-da14ca3c2f71.png">

시스템 콜 메크로를 등록해준다.
_____________________________________________________
## trap.c

<img width="602" alt="image" src="https://user-images.githubusercontent.com/122242217/231447356-d0e27551-e983-48b7-974b-a864dd556fbb.png">

<img width="323" alt="image" src="https://user-images.githubusercontent.com/122242217/231447767-f206ee87-5d47-4b6d-b1c9-3558c1f38117.png">

25 26번줄에서 SETGATE를 통해 129 130 인터럽트를 유저모드에서 사용할 수 있게 만들어 주고, trap 함수에서 129 130 인터럽트에 대해 각각 schedulerLock과 scheculerUnlock을 호출해 준다.

_____________________________________________________

# 3. 스케줄링 알고리즘 구현

_____________________________________________________
## proc.h

<img width="585" alt="image" src="https://user-images.githubusercontent.com/122242217/231481352-3b5b1163-a277-4168-b18c-33ea6cbcb52f.png">

다음과 같이 프로세스 구조체에 레벨 time_quantum 우선순위를 의미하는 변수를 추가해 주었다. 
_____________________________________________________
## proc.c

<img width="575" alt="image" src="https://user-images.githubusercontent.com/122242217/231481945-d5057524-d3a7-46ef-874d-36503a93a497.png">

다음과 같이 Mlfq구조체를 만들고 생성된 프로세스의 주소값을 담아주는 구조체 배열 addr, 
각각의 레벨에 존재하는 프로세스의 갯수를 의미하는 num, schedulerLock을 호출 했을 때, 
해당 프로세스의 주소값이 들어가는 lock_proc을 선언해 주었다.

### pinit
    함수는 Mlfq의 값들을 초기화 해주는 기능을 한다. 모두 0으로 리셋을 해준다.

### allocproc
    처음 프로세스가 만들어지면 이 함수를 통해서 프로세스의 속성과 mlfq의 값을 최신화 해준다. 

### exit
    프로세스가 종료 되었을 때 이 함수를 통해 정리를 해준다. 만약, lock된 프로세스가 종료 되었다 
    면, ptable.Mlfq.lock_proc이 0이 아닌 주소값이 들어가있을 것이고 이를 0으로 리셋해 준다.
    그 외의 경우에 대해서는 이중 for문을 돌려서 종료하려는 프로세스의 pid와 같은 pid를 갖고                  
    프로세스를 지우기 위해 해당 프로세스 기준으로부터 뒤에서부터 앞으로 밀착 시켜서 해당 프로세스를
    지워준다. 그리고 그 레벨의 총 프로세스 갯수를 한개 줄여주고 delete_done로 jump해준다. 
    그 후 프로세스를 죽은 상태로 만들어 준다. 

### mlfq_down
    프로세스의 레벨을 내려주는 함수이다. 레벨이 0에서 1이 되는 경우와 1에서 2가되는 경우로 나누고,   
    프로세스가 들어가는 레벨의 맞는 값들을 초기화해주고, 전에 있던 레벨을 내려가는 프로세스 기준으로
    앞으로 밀착 해준다.

### priority_boosting
    global tick이 100이 될때 모든 프로세스를 L0로 올려주는 함수이다. 우선, L1의 프로세스를 
    L0로 올려준다. 그 다음에 L2의 프로세스를 L0로 옯겨준다. 이때 올려줄 때 그전에 있던 큐는 0으 
    로 리셋을 해준다. 마지막으로 올라온 프로세스들의 priority와 time_quantum, level을 초기 
    화해주고, global tick즉 ticks를 0으로 리셋해준다.

### scheduler
    이 함수에서 스케줄링이 구현이 된다. 우선, ptable.Mlfq.addr을 돌면서 state가 RUNNABLE 
    한 프로세스를 찾으면 그 프로세스에 대해 스케줄링을 한다. 
     


<img width="458" alt="image" src="https://user-images.githubusercontent.com/122242217/232314119-6298113b-da04-4097-aa0e-8acd380d3ecc.png">


    위의 부분은 L2에서의 우선순위와 FCFS를 구현한 부분이다. L2를 돌면서 priority값이 가장 작고 
    제일 앞에 있는 프로세스에게 cpu를 할당하는 것이다. 

    또한, 만약 schedulerLock 함수에 의해 ptable.Mlfq.lock_proc에 프로세스의 주소값이   
    들어 온다면 그 프로세스를 최우선으로 실행할 수 있게 해준다.

    ticks가 100을 넘기게되면 priority boost를 일어나게 해준다.
    마지막으로, time_quantum값에 따라 레벨을 내려준다.

### getLevel
    현재 프로세스의 level을 리턴해 준다.

### setRriority
    해당 pid를 갖는 프로세스의 priority값을 변경해 준다.

### schdulerLock
    비밀번호가 맞았을때, lock_proc에 현재 프로세스를 넣어준다.
    비밀번호가 틀렸다면, 명세서와 같이 출력하고 강제 종료 시킨다.

### schdulerUnlock
    비밀번호가 맞았다면, 우선, L0에서 init shell을 위한 첫번째 두번째 인덱스를 제외하고 나머지 
    를 뒤로 한칸씩 밀고 세번째 인덱스에 현재 프로세스를 넣어준다. 그리고 그에 맞게 현재 프로세스의 
    상태를 초기화 해준다. 
    
    비밀번호가 틀렸다면, 명세서와 같이 출력하고 강제 종료 시킨다.
_____________________________________________________


## trap.c

<img width="638" alt="image" src="https://user-images.githubusercontent.com/122242217/232312620-569875e2-cff5-4204-9310-edcbac0bd7f4.png">


위의 조건문은 현재 프로세스의 상태가 RUNNING이고, time 인터럽트가 발생할 때 만족한다. 즉, 활동중인 프로세스에서 1틱당 동작한다. 이때 현재 활동중인 time_quantum이 1 감소한다. 이때, 프로세스의 레벨이 2일때 프로세스의 priority 값을 0까지 감소시켜주고 time_quantum을 다시 8로 맞춰준다.그리고 마지막으로 yield()함수를 호출해서 cpu를 놓는다. 이는 1tick마다 놓는다고 생각하면 된다. 

_____________________________________________________

# 4. trouble shooting

_____________________________________________________
과제의 testcase를 받아서 돌려보았을 때, 2개의 프로세스에 대해서만 출력이 되고 멈추었다. 
이는 처음에 내가 xv6에 대해 잘못 이해했기 때문이다. 나는 처음에 예를 들어 l0에 A B라는 프로세스가 순서대로 있다면,
4틱 동안 A프로세스가 cpu를 잡고 4틱안에 일이 안 끝나면 레벨에 내려간다고 생각해서 mlfq_down함수에서 무조건 가장 앞에 있는 
프로세스를 내려주었다. 하지만, 이것은 틀린 생각이었다. 실제로 커널이 short-term 스케줄링을 해주는데 위의 예시의 경우 A와 B가 1틱마다 번갈아 가며 
작업을하고 작업이 끝나지 않았다면 A보다 B가 먼저 내려가는 경우가 있다. 즉, 항상 가장 앞에있는 프로세스가 내려가는 것은 아니다. 이부분에 대해서 mlfq_down함수를 수정하니
정상적으로 돌아갔다. 


_____________________________________________________
# 5. Result

_____________________________________________________

다음은 조교님이 주신 testcase에 대한 출력값이다.

<img width="458" alt="image" src="https://user-images.githubusercontent.com/122242217/232319361-efd1edeb-32a8-4b78-8ec0-92b3a58789f4.png">

이는 부모 프로세스에서 4개의 자식프로세스를 생성해서 for문을 돌면서 프로세스가 어느 레벨에 있는지 확인하는 프로그램이다. 
위 사진과 같이 정상적으로 출력이 된다.

