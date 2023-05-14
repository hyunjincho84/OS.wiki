# 1.Process managment

+ ## exec2
  + ### design 
   기존의 exec 함수와 모두 같이 동작하지만, 페이지 할당 갯수가 다르므로 그 부분만 수정할 것이다.
  + ### implement
   기존 exec함수에서 스택용 페이지와 가드용 페이지를 받아 주는 부분은 다음과 같다.
   
<img width="410" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/0eedfe87-0685-4230-a60e-fb1acc8ce303">

   이 부분을 다음과 같이 수정해 주었다.

<img width="500" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/044152f6-790e-40cb-b0e6-aeac9bdc281f">


## Process memory limitation
   + ### design
   
   + ### implement 
   프로세스의 memory limit을 나태내주기위해 proc 구조체에 limit을 선언해 주었고, 처음 프로세스가 만들어 질 때 0으로 리셋해 주었다.

   함수 구현은 다음과 같다
   
   <img width="407" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/51497ee0-39eb-4bf0-ba5d-610d43f5e165">

위의 두 함수를 시스템콜로 등록해 주었다.
 이 함수가 유효하기 위해서 proc.c에서의 프로세스의 크기를 증가시키는 함수 growproc에서 다음과 같은 조건을 추가해 주었다.

<img width="378" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/e41ceb77-f6e5-4c5d-bc8c-c724644847b3">


## pmanager

   우선, sh.c의 main함수를 통해서 명령어를 받아올 때 

```
while(getcmd(buf, sizeof(buf)) >= 0)
```
를 사용한다는 것을 알았고, 이를 활용해서 명령어를 받아올것이다.

### list
list함수를 호출해 주는 방식을 사용하였다

list 함수의 구현은 다음과 같다

<img width="1101" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/b4f4d11b-592f-48cb-8da0-d422f4ad3313">

unused와 zombie 즉, 죽을 프로세스를 제외하고 출력해 주었다.

### kill
kill 부분은 다음과 같이 구현해 주었다.

<img width="541" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/887bf394-376a-403b-a149-c8912439fd21">

여기서 atoi함수에 buf를 넣어 그중 숫자만 추출하기 위해 기존 atoi함수를 다음과 같이 변형해 주었다.

<img width="211" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/c009c75b-c1d8-4460-ab8d-b7a08e69cfc0">

그 후 기존의 kill함수를 사용하여 프로세스를 kill 해주었다.

### execute
이 부분이 제일 고생했던 부분이였던 것 같다.

우선, 구현은 다음과 같다.

<img width="284" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/03cb2e75-4f26-4d1a-9b45-4adbaaec3bc8">
<img width="306" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/46680a85-900a-49d3-93e6-186ac25111ef">

우선, 큰 틀은 path와 stack 페이지 갯수(stacksize)를 받아와서 페이지 갯수가 조건에 맞다면, exec2함수를 호출해 주는 방식이다. 이때 fork를 두번 해준 이유는 execute한 함수를 돌리더라도 pmanager 프로그램을 실행하기 위함이다. 그리고 명령어에서 path와 stacksize를 strtok을 사용하려 했지만, 구현되어있지 않았기 때문에 수동으로 받아 주었다.

### memlim

<img width="480" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/c809171d-8796-42c1-9910-baa961157980">

execute와 같은 방식으로 인자를 받아오고, 이것을 활용해서 setmemorylimit을 호출한다.

### exit
exit함수를 호출해서 프로그램을 종료한다.








