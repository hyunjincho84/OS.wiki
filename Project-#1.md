1. 함수 5개의 시스템콜 등록


_____________________________________________________
syscall.h

<img width="276" alt="image" src="https://user-images.githubusercontent.com/122242217/231449410-af92a89a-8450-4ee9-832b-80bf198153d5.png">

시스템콜 번호를 부여해준다.

_____________________________________________________
defs.h

<img width="276" alt="image" src="https://user-images.githubusercontent.com/122242217/231451695-07fd2e9c-5258-48c3-b111-136108b88d71.png">

함수선언을 해준다.
_____________________________________________________

user.h

<img width="276" alt="image" src="https://user-images.githubusercontent.com/122242217/231450165-f1f556e7-689d-4ae2-b3a1-17c3064236d7.png">

함수를 선언해 준다.
_____________________________________________________
proc.c
구체적 함수를 구현해 준다.
_____________________________________________________
sysproc.c


<img width="346" alt="image" src="https://user-images.githubusercontent.com/122242217/231448384-71f1a353-be41-4646-86ed-476f058c485a.png">
<img width="346" alt="image" src="https://user-images.githubusercontent.com/122242217/231448436-e3d9e11f-6f6c-4c63-b516-359ea5de77c2.png">

위와 같이 wrapper function을 만들어준다. 함수 안에서 argint()함수는 인자를 받아오는 함수이다.

_____________________________________________________
usys.S

<img width="276" alt="image" src="https://user-images.githubusercontent.com/122242217/231452876-63fa0218-5a70-4d05-b6d9-031bdd9a5c99.png">

유저 라이브러리에 들어가는 함수 선언해 준다.

_____________________________________________________
syscall.c

<img width="309" alt="image" src="https://user-images.githubusercontent.com/122242217/231453060-0e531059-211a-41ea-b0e8-6b5ebb250a58.png">

<img width="394" alt="image" src="https://user-images.githubusercontent.com/122242217/231453095-683f1680-d3a1-4323-b70e-da14ca3c2f71.png">

시스템 콜 메크로를 등록해준다.
_____________________________________________________
trap.c

<img width="602" alt="image" src="https://user-images.githubusercontent.com/122242217/231447356-d0e27551-e983-48b7-974b-a864dd556fbb.png">

<img width="323" alt="image" src="https://user-images.githubusercontent.com/122242217/231447767-f206ee87-5d47-4b6d-b1c9-3558c1f38117.png">

25 25번에서 SETGATE를 통해 129 130 인터럽트를 유저모드에서 사용할 수 있게 만들어 주고, trap 함수에서 129 130 인터럽트에 대해 각각 schedulerLock과 scheculerUnlock을 호출해 준다.



_____________________________________________________



