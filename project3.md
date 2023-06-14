# multi indirect
 + ## design
   + 기존 xv6는 우선적으로 direct 영역에 저장을 하고 이 영역에 못 담는 다면 single indirect에 저장을 한다
     이 방식 그대로 double indirect, triple indirect로 확장을 시켜준다.

 + ## implement
   + ### fs.h
```
#define NDIRECT 10
#define NINDIRECT (BSIZE / sizeof(uint))
#define NDINDIRECT (NINDIRECT * NINDIRECT)
#define NTINDIRECT (NDINDIRECT * NINDIRECT)
#define MAXFILE (NDIRECT + NINDIRECT + NDINDIRECT + NTINDIRECT)

// On-disk inode structure
struct dinode {
  short type;           // File type
  short major;          // Major device number (T_DEV only)
  short minor;          // Minor device number (T_DEV only)
  short nlink;          // Number of links to inode in file system
  uint size;            // Size of file (bytes)
  uint addrs[NDIRECT+3];   // Data block addresses
};
```
기존에서 NDIRECT의 갯수를 2개 줄이고(각각 더블, 트리플을 위한 자리 확보), addrs의 크기를 2개 증가 시켜 준다. 
또한, double indirect와 triple indirect의 크기를 선언 해주고, MAXFILE에 대한 값도 고쳐준다.
   + ### fs.c
    이곳에서는 bmap과 itrunc 함수에서 single indirect 부분과 비슷한 방식으로 double indirect와 triple indirect부분을 추가 해 줄 것이다.
    bmap 함수에서 bn변수를 정확히 포인팅 할수 있도록 / 와 %을 적절히 활용 하였다.

# Symbolic Link
 + ## Design
   + 심볼릭 링크를 만들게 되면 심볼릭 타입으로 링크를 create을 하고, 다른 정보는 필요없이 링크된 파일의 path만 넣어 주었다.
 + ## Implement
   + ### stat.h
    ```
    #define T_SYMLINK 4
    ```
    심볼릭 타입을 추가해 주었다.
   + ### file.h
    ```
    uint name[1000];
    ```
    inode에 위와같은 인자를 추가해서 path를 받아올 것이다. path의 길이는 넉넉잡아 1000으로 정하였다.

   + ### sys_symlink
```
int sys_symlink(void)
{
  char *target, *path;
  struct inode *ip;

  if (argstr(0, &target) < 0 || argstr(1, &path) < 0)
    return -1;
  // cprintf("target:%d, path:%s\n", (uint)target, path);

  begin_op();
  // create will have the lock for the inode ip
  if ((ip = create(path, T_SYMLINK, 0, 0)) == 0)
  {
    end_op();
    return -1;
  }
  int i = 0;
  while(target[i])
  {
    ip->name[i] = (uint)target[i];
    i++;
  }
  iupdate(ip);
  iunlockput(ip);
  end_op();
  return 0;
}
```

우선 인자를 받아오고, stat.h에 선언된 심볼릭 타입으로 create을 해주었고, addrs의 한칸한칸 원본파일의 path를 넣어주었다.
   + ### fs.c
    readi에서 다음과 같은 조건을 추가해주었다. 또한 sysfile.c sys_open에도 다음과 같은 조건을 추가해서 링크 파일을 열때 원본
    파일이 열릴수 있게 했다.

```
if(ip->type == T_SYMLINK)
  {
    char path[1000];
    int i = 0;
    while(ip->name[i])
    {
      path[i] =(char)ip->name[i];
      i++;
    }
    path[i] = 0;
    if(path[0] == 0)
      return n;
     if ((ip = namei(path)) == 0)
    {
      end_op();
      return -1;
    }
  }
```
exec함수에서 readi로 inode를 읽고 그 안의 정보를 실행한다. 그래서 readi 함수에서 위에서 넣어주었던 name을 한 글자씩 path로 복사해주고 이 path를 namei로 불러와서
불러온 것을 토대로 readi를 실행한다.

   + ### ln.c
    여기에서의 메인 함수는 조건에 맞게 실행될 수 있게끔 바꿔주었다.
```
int main(int argc, char *argv[])
{
  if (argc != 4)
  {
    printf(2, "Usage: ln old new\n");
    exit();
  }

  if (strcmp(argv[1], "-h") == 0)
  {
    printf(1, "inside hard\n");
    if (link(argv[2], argv[3]) < 0)
    {
      printf(1, "%s\n", argv[2]);
      printf(1, "%s\n", argv[3]);
      printf(2, "link %s %s: failed\n", argv[1], argv[2]);
    }
    exit();
  }
  else if (strcmp(argv[1], "-s") == 0)
  {
    printf(1, "inside sym\n");
    int a = symlink(argv[2], argv[3]);
    if (a < 0)
    {
      printf(1, "%s\n", argv[2]);
      printf(1, "%s\n", argv[3]);
      printf(2, "link %s %s: failed\n", argv[1], argv[2]);
    }
    open(argv[3],4);
    open(argv[2],4);
    exit();
  }
  exit();
}
```
-s일 경우 각각의 파일을 open 두번해준 이유는 xv6 내부 문제로 원본파일이 열리기 전에 링크된 파일은 실행이 안되기 때문에 열어주었다.

# Sync
 + ## Design
   + 목표는 특정 상황에서 buffer를 flush해 주는 것이고, 이는 end_op에서 발생한다. 이때 flush할때의 조건을 고쳐준다.
 + ## Implement
   + ### log.c
```
int sync(void)
{
  acquire(&log.lock);

  while (log.committing || log.outstanding)
    sleep(&log, &log.lock);

  log.committing = 1;
  release(&log.lock);

  commit();
  acquire(&log.lock);
  log.committing = 0;
  wakeup(&log);
  release(&log.lock);

  return log.lh.n;
}
```
sync()함수는 기본적으로 end_op에서의 do_commit 으로 들어가는 부분과 비슷한 형식으로 flush를 해준다.

end_op()에는 begin_op와 같은 조건을 추가해 줘서 buff가 가득찼을 때 commit을 하게끔 만들어 준다.


# Trouble Shooting
 + 심볼릭 함수를 구현할 때 name에 원본 파일의 path를 넣어줄 때 그냥 name을 배열로 선언하지 않고, uint name;으로 선언해서
   한번에 넣어주었는데 target의 path도 배열이기에 제대로 받아오지 못했다. 그래서 이 부분을 name도 배열로 선언하고, 한글자 씩
   받아오니 잘 실행될 수 있었다. 
 + 심볼릭 링크를 구현하면서 xv6 내부 문제로 인해, 링크 파일을 실행하기 전에 링크파일을 실행시키고, 원본파일을 실행 시켜야 링크 파일이
   제대로 실행 될 수 있었다. 그래서 ln.c의 main 함수에서 한번씩 open을 해 주었다.

# Test
 + ## Triple Direct
참고문헌: https://github.com/dycha0430/HYU-ELE3021/blob/7b54f60dcb04f3dd17e50842ce5c3dc523f5e34e/xv6-public/synctest.c#L16

<img width="170" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/11d1a700-3cf5-4960-ba97-c015bf71cbca">

다음과 같이 큰 파일을 쓰고 읽기가 가능하다.

 + ## Symbolic link
    
<img width="170" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/ed96bf44-7c43-404e-877e-b555923724eb">

여기에서 link1 파일은 실행시 link1을 출력한다.

<img width="194" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/a5398d90-60c8-434d-a992-01b19049486e">

원본 파일을 지우면 링크 파일 실행이 안된다.

<img width="194" alt="image" src="https://github.com/hyunjincho84/OS/assets/122242217/a75863fb-963e-4052-b57c-f647baf6a493">


링크 파일에 write를 하면 원본 파일에도 write된다. 원본파일의 사이즈도 증가했다.
    
  + ## Sync
ln.c에서 심볼릭 링크 파일을 만들 때, sync를 해주었다면 다시 재부팅 했을 때 ls 명령어를 치면 링크 파일이 남아있었고, sync를 해주지 않는다면, 링크파일이 디스크에 써지지 않아서 
링크 파일이 없었다.

