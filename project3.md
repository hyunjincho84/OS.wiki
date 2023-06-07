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

   ++ ### fs.c
    이곳에서는 bmap과 itrunc 함수에서 single indirect 부분과 비슷한 방식으로 double indirect와 triple indirect부분을 추가 해 줄 것이다.
    bmap 함수에서 bn변수를 정확히 포인팅 할수 있도록 / 와 %을 적절히 활용 하였다.


#Sync
 + # Design
   + 목표는 특정 상황에서 buffer를 flush해 주는 것이고, 이는 end_op에서 발생한다. 이때 flush할때의 조건을 고쳐준다.
 + # Implement
   + ## log.c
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
    

