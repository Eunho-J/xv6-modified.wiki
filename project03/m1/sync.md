# Sync

Sync를 구현하기에 앞서, 기존 xv6의  `sys_write()`의 동작 방식은 `filewrite()`를 호출하여 `writei()`를 통해 disk에 바로 data를 쓰는 형태이다.

과제 요구사항에 맞추어, buffer에 우선 write를 수행하고, buffer가 가득 차거나 `sys_sync()`가 호출되었을 경우에만 `commit()`을 수행할 수 있도록 아래의 변경사항들을 적용하였다.



### end_op 가 아닌 log_write에서의 조건부 commit 호출

`commit()`의 호출 주체를 `end_op()`에서 `log_write()`로 변경하였고, 버퍼가 가득 찼을 경우에만 호출하도록 하였다.  

```c
void
begin_op(void)
{
  acquire(&log.lock);
  while(1){
    if(log.committing){
      sleep(&log, &log.lock);
    } else if(log.lh.n + (log.outstanding+1)*MAXOPBLOCKS > LOGSIZE){
      // this op might exhaust log space; wait for commit.
      sleep(&log, &log.lock);
    } else {
      log.outstanding += 1;
      release(&log.lock);
      break;
    }
  }
}

void
end_op(void)
{
  acquire(&log.lock);
  log.outstanding -= 1;
  if(log.committing)
    panic("log.committing");
  wakeup(&log);
  release(&log.lock);
}


void
log_write(struct buf *b)
{
  int i;

  acquire(&log.lock);
  while (log.committing) // commit 중이면 기다린다.
  {
    sleep(&log, &log.lock);
  }
  
  if (log.lh.n >= LOGSIZE || log.lh.n >= log.size - 1) {
    // 로그가 가득 찬 상태이면 log_write 수행 전에 commit이 필요하다.
    log.committing = 1;
    release(&log.lock);

    commit();

    acquire(&log.lock);
    log.committing = 0;
    wakeup(&log);
    // panic("too big a transaction");  ->패닉의 필요성 사라짐.
  }
  
  //...생략...
    
}
```



### bget에서의 commit 호출과 sync의 구현

`bget()` 호출 시 할당되지 않은 buffer가 있을 경우 해당 buf를 사용하지만, 없을 경우 기존 할당 된 buf 중 사용중이지 않은 buf를 재할당하여 사용하게 된다. 이때 미사용 buf는 있지만 아직 commit이 되지 않은 상태이면, `sync()`를 호출하여 commit을 수행해 준다.

```c
static struct buf*
bget(uint dev, uint blockno)
{
  //...생략...

loop: // 참조는 0이지만 아직 commit이 되지 않은 버퍼 존재시 commit 후 다시 찾도록 loop 설정
  for(b = bcache.head.prev; b != &bcache.head; b = b->prev){
    if(b->refcnt == 0 && (b->flags & B_DIRTY) == 0) 
    {
      b->dev = dev;
      b->blockno = blockno;
      b->flags = 0;
      b->refcnt = 1;
      release(&bcache.lock);
      acquiresleep(&b->lock);
      return b;
    } 
    else if(b->refcnt == 0 && (b->flags & B_DIRTY) != 0) 
    {
      // sync to check if there were buf that refcnt == 0 but B_DIRTY
      sync();
      goto loop;
    }
  }
  
  panic("bget: no buffers");
}
```

sync가 호출된 시점에서 `log.committing == 1`인 경우(이미 현 buf에 대해 commit이 진행중인 경우) sync 동작 수행 없이 return을 호출해도 되지만, 혹시나 모를 예외를 방지하기 위해 commit이 끝날 때까지 sleep 후 수행하도록 하였다.

```c
//log.c
void
sync(void)
{
  acquire(&log.lock);
  while (log.committing)
  {
    sleep(&log, &log.lock);
  }
  log.committing = 1;
  release(&log.lock);

  commit();

  acquire(&log.lock);
  log.committing = 0;
  wakeup(&log);
  release(&log.lock);
}
```

