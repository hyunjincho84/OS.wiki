# 시스템콜 등록
 + ## defs.h
	
<img width="644" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/c6907f69-e17e-4b80-8a1b-b5b7c774b67b">
<img width="386" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/b7b97767-b342-456b-8516-e9df0d1b065e">


 + ## user.h
<img width="583" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/6c9f10c1-9616-4b79-9b85-6219fd20b855">

 + ## usys.S
<img width="204" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/826cfd77-9742-4612-9cce-e6adbd5078b2">

 + ## syscall.h
<img width="249" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/71feef68-c1ad-4950-999c-a5ace3f5ca7d">

 + ## syscall.c
<img width="287" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/2b2dde99-5401-4a0e-8992-0d32ae07a1b8">
<img width="356" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/13d526d8-b5d6-427e-894b-02d078f75df4">

+ ## sysproc.c
<img width="638" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/0b82cdb0-704e-427f-80af-0f44c7dba7ff">
<img width="417" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/f0768413-19d2-4a38-b0f8-61b81ac2bd30">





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
   while문으로 명령어를 받아와서 exit이라는 명령어가 들어올 때까지 돌릴 것이다. 그리고 들어온 명령어에 맞게 동작하게 디자인하겠다.


   + ### implement 
   프로세스의 memory limit을 나태내주기위해 proc 구조체에 limit을 선언해 주었고, 처음 프로세스가 만들어 질 때 0으로 리셋해 주었다.

   함수 구현은 다음과 같다
  ```
int setmemorylimit(int pid, int limit)
{
	struct proc *p;
	int flag = 0;
	if (pid < 0 || limit < 0 || limit > 1000000001)
		return -1;
	for (p = ptable.proc; p < &ptable.proc[NPROC]; p++)
	{
		if (p->pid == pid)
		{
			if (p->sz  > limit)
				return -1;
			else
			{
				p->limit = limit;
				flag = 1;
			}
		}
	}

	if (flag == 1)
		return 0;
	else
		return -1;
}
```
 
  
위의 함수를 시스템콜로 등록해 주었다.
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

<img width="946" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/6b96a3b7-ec1c-456d-9a3d-fe3cd3c08707">

unused와 zombie 즉, 죽을 프로세스를 제외하고 출력해 주었다.

### kill
kill 부분은 다음과 같이 구현해 주었다.

<img width="538" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/6f95c0d4-69e0-434d-a1e9-7b4f5dbe4887">

여기서 atoi함수에 buf를 넣어 그중 숫자만 추출하기 위해 기존 atoi함수를 다음과 같이 변형해 주었다.

<img width="211" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/c009c75b-c1d8-4460-ab8d-b7a08e69cfc0">

그 후 기존의 kill함수를 사용하여 프로세스를 kill 해주었다.

### execute

구현은 다음과 같다.

<img width="284" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/03cb2e75-4f26-4d1a-9b45-4adbaaec3bc8">
<img width="306" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/46680a85-900a-49d3-93e6-186ac25111ef">

우선, 큰 틀은 path와 stack 페이지 갯수(stacksize)를 받아와서 페이지 갯수가 조건에 맞다면, exec2함수를 호출해 주는 방식이다. 이때 fork를 두번 해준 이유는 execute한 함수를 돌리더라도 pmanager 프로그램을 실행하기 위함이다. 그리고 명령어에서 path와 stacksize를 strtok을 사용하려 했지만, 구현되어있지 않았기 때문에 수동으로 받아 주었다.

### memlim

<img width="480" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/c809171d-8796-42c1-9910-baa961157980">

execute와 같은 방식으로 인자를 받아오고, 이것을 활용해서 setmemorylimit을 호출한다.

### exit
exit함수를 호출해서 프로그램을 종료한다.


------------------------------------------------------------------------------------------------------------------------------------

# LWP
## design
   쓰레드를 만들때 기존의 프로세스에서 uvm부분 바로 위에 가드용 페이지와 스택용페이지를 쌓는 형식으로 디자인하였고, sbrk의 경우 malloc을 할때 시스템콜이 호출이되고 그 시스템 콜에서 growproc을 호출해 준다. 나는 구조적으로 malloc을 할 경우 쓰레드들의 uvm 가장위에 할당을 하게끔 디자인을 하였다.
## implement
   + ### thread_create
```
int thread_create(thread_t *thread, void *(*start_routine)(void *), void *arg)
{
	struct proc *curproc;
	struct proc *th;
	struct proc *p;
	uint sp;
	uint ustack[2];
	// cprintf("inside create\n");
	if ((th = allocproc()) == 0)
	{
		return -1;
	}
	acquire(&ptable.lock);
	nextpid--;
	curproc = myproc();

	for (int i = 0; i < NOFILE; i++)
		if (curproc->ofile[i])
			th->ofile[i] = filedup(curproc->ofile[i]);
	th->cwd = idup(curproc->cwd);
	safestrcpy(th->name, curproc->name, sizeof(curproc->name));

	curproc->sz = PGROUNDUP(curproc->sz);
	// cprintf("create tid %d sz:%d\n", curproc->tid, curproc->sz);
	if ((curproc->sz = allocuvm(curproc->pgdir, curproc->sz, curproc->sz + 2 * PGSIZE)) == 0)
	{
		return -1;
	}
	clearpteu(curproc->pgdir, (char *)(curproc->sz - 2 * PGSIZE));

	sp = curproc->sz;
	th->sz = curproc->sz;
	th->tid = ++nexttid;
	th->mainthread = curproc;
	th->pid = curproc->pid;
	th->isthread = 1;
	th->pgdir = curproc->pgdir;
	th->parent = curproc->parent;
	th->retval = 0;
	curproc->th_num++;
	for (p = ptable.proc; p < &ptable.proc[NPROC]; p++)
	{
		if (p->pid == curproc->pid && p->tid != 0)
		{
			p->sz = curproc->sz;
			p->pgdir = curproc->pgdir;
		}
	}
	*th->tf = *curproc->tf;
	*thread = th->tid;

	ustack[0] = 0xffffffff;
	ustack[1] = (uint)arg;
	sp -= 8;
	if (copyout(curproc->pgdir, sp, ustack, 8) < 0)
		return -1;

	th->tf->eax = 0;
	th->tf->eip = (uint)start_routine;
	th->tf->esp = sp;

	th->state = RUNNABLE;

	// cprintf("\ncreated tid: %d\n", th->tid);
	release(&ptable.lock);
	return 0;
}
```
우선, 새로 만들 쓰레드를 alloc 해준다. 그 다음 메인 쓰레드에서 연 파일들을 복사해 주고, curproc->sz를 페이지 단위로 올려주고, 가드페이지와 스택패이지를 alloc 해준다. 그 후 쓰레드의 기본적인 변수들을 선언해 주고, trapframe도 복사해주고 만들어진 쓰레드의 스택에 선언된 ustack 값을 넣어준다. 그 후 th->tf의 필요한 값들을 선언해준다.

   + ## thread_exit
```
void thread_exit(void *retval)
{
	struct proc *th = myproc();
	// struct proc *p;
	int fd;
	// cprintf("\ntid:%d\n", th->tid);

	if (th->tid == 0)
	{
		return;
	}

	// cprintf("aaaatid:%d th->reval:%d\n", th->tid, th->retval);
	for (fd = 0; fd < NOFILE; fd++)
	{
		if (th->ofile[fd])
		{
			fileclose(th->ofile[fd]);
			th->ofile[fd] = 0;
		}
	}

	acquire(&ptable.lock);
	th->retval = retval;

	wakeup1(th->mainthread);
	th->state = ZOMBIE;
	// cprintf("\nexit th:%d\n", th->tid);
	sched();

	panic("thread zombie exit");
}
```
exit함수는 열려있는 파일을 닫아주고, th->retval을 설정해주고 th->state 를 좀비로 만들어서 sched에서 죽게해준다.

   + ## thread_join
```
int thread_join(thread_t thread, void **retval)
{
	struct proc *p;
	// int havekids;
	struct proc *curproc = myproc();
	acquire(&ptable.lock);
	for (;;)
	{
		// havekids = 0;
		for (p = ptable.proc; p < &ptable.proc[NPROC]; p++)
		{
			if (p->mainthread != curproc || p->tid != thread)
				continue;
			if (p->state == ZOMBIE)
			{
				// Found one.
				*retval = p->retval;
				// cprintf("bbbbtid:%d th->reval:%d\n", p->tid, *retval);
				kfree(p->kstack);
				// deallocuvm(p->pgdir, p->start_sp + 2 * PGSIZE, p->start_sp);
				p->kstack = 0;
				p->pid = 0;
				p->parent = 0;
				p->name[0] = 0;
				p->killed = 0;
				p->tid = 0;
				p->isthread = 0;
				p->state = UNUSED;
				p->mainthread = 0;
				// p->retval = 0;
				// cprintf("\njoin th:%d\n", p->tid);
				release(&ptable.lock);
				return 0;
			}
		}

		// Wait for children to exit.  (See wakeup1 call in proc_exit.)
		sleep(curproc, &ptable.lock); // DOC: wait-sleep
	}
}
```
thread_join은 자원을 회수해 준다. 해당되는 쓰레드를 찾아서 kstack을 회수해 준고, *retval을 설정해 준다.  

   ## exec
     + clean_all_threads
```
void clean_all_threads()
{
	struct proc *p;
	struct proc *curproc = myproc();
	int a = 0;
	acquire(&ptable.lock);
	curproc->sz = PGROUNDUP(curproc->sz);
	for (p = ptable.proc; p < &ptable.proc[NPROC]; p++)
	{
		if (p->pid == curproc->pid && p->tid != curproc->tid)
		{
			kfree(p->kstack);
			p->kstack = 0;
			p->pid = 0;
			p->parent = 0;
			p->name[0] = 0;
			p->killed = 0;
			p->tid = 0;
			p->isthread = 0;
			p->state = UNUSED;
			p->mainthread = 0;
			a++;
		}
	}
	deallocuvm(curproc->pgdir,curproc->sz, curproc->sz - a * 2 *PGSIZE);
	release(&ptable.lock);
}
```
exec를 제외한 나머지 프로세스의 자원을 모두 회수해주고 dealloc을 통해서 uvm의 크기를 줄여준다. 이 함수를 exec함수에서 제일 처음에 호출해 준다.

   ## kill ,exit
     kill을 할 경우 프로세스의 killed를 1로 설정해주고 trap.c에서 exit 함수를 호출해 준다. 이때 exit 함수에서 join과 비슷하게 쓰레드일 경우 자원 회수를 해 주었다.

   ## sbrk
     sbrk의 경우 malloc을 할때 시스템콜이 호출이되고 그 시스템 콜에서 growproc을 호출해 준다. 나는 구조적으로 malloc을 할 경우 쓰레드들의 uvm가장위에 할당을 하게끔 디자인을 하였다. 그러기 위해서 쓰레드마다 sz를 최상단으로 맞추어 공유하고, pgdir을 공유하게 만들어 주었다. 
즉, thread_create와 growproc 함수에서
```
for (p = ptable.proc; p < &ptable.proc[NPROC]; p++)
	{
		if (p->pid == curproc->pid && p->tid != 0)
		{
			p->sz = curproc->sz;
			p->pgdir = curproc->pgdir;
		}
	}
```
이를 해서 sz와 pgdir을 같게 만들어주었다. growproc에서는 if조건에서 p->tid!=0의 조건을 빼주었다.

#test
+ ## exec2 setmemorylimit pmanager
memtest 는 페이지 크기 만큼 malloc을 해주는 함수이다. 

<img width="400" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/38b623ae-05ec-4826-8fb9-5de32319911c">


다음은 pmanager의 test이다 pmanager에 exec2와 setmemory가 포함되어있다.

![image](https://github.com/hyunjincho84/OS/assets/122242217/8692a5a3-b5a3-4e1e-aec7-823648e2e3f5)

+ ## thread
![image](https://github.com/hyunjincho84/OS/assets/122242217/d6672422-c17b-420d-aa29-9137928b28d3)

![image](https://github.com/hyunjincho84/OS/assets/122242217/f26c9c3f-55b1-48e2-9ffc-39ff63d0754a)
모두 결과가 잘 나왔다.













# trouble shooting
기존 thread_test.c에서 test1에서는 2개의 쓰레드만 만들지만, 그냥 궁금해서 5개의 쓰레드를 만들고 종료하게끔 했을 때, retval을 제대로 받아주지 못했다. 이는 내가 thread_join함수에서 continue에 들어가는 조건문에 p->tid != thread 즉 해당 쓰레드를 종료하겠다 라는 조건을 빼먹었기 때문이었다.


thread_exec.c의 테스트 케이스에 대해서 원래는 새로 만들어지는 thread의 parent를 mainthread로 이어주었다. 하지만, 이것 때문에 hello를 출력하는 파일에서 exit함수를 호출해 주었을 때, wakeup1을 메인 쓰레드의 부모가 아닌 이미 지워진 mainthread를 깨워주어서 프로그램이 얼어버렸다. 그래서 새로 만들어지는 thread의 parent를 mainthread의 부모 프로세스로 이어주니 제대로 작동할 수 있었다. 

sbrk를 하는중 처음에는 growproc에서만 각각의 쓰레드의 sz를 malloc을 호출한 쓰레드와 같게 설정해 주었는데 생각해보니 애초에 각각의 쓰레드의 sz가 프로세스의 전체 sz와 같지 않아서 문제가 생겼었다. 그래서 thread_create 함수에서 pid가 같은 쓰레드의 sz와 pgdir을 공유하게 만들어 주었다.


