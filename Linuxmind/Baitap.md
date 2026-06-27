# Tổng hợp kết quả các bài tập C trên Linux Mint
## Bài tập 1: Process Tree
```c
Code:

    ps -p $$ -o pid,ppid,comm
    pstree -p -s $$

Result:
    PID   PPID COMMAND
    8914  8903 bash

    systemd(1)───systemd(1380)───gnome-terminal-(8903)───bash(8914)───pstree(9070)

```


## Bài tập 4: Signal & Process Control
``` c
Vim code:

    #include <stdio.h>
    #include <stdlib.h>
    #include <signal.h>
    #include <unistd.h>
    #include <sys/wait.h>

    pid_t vim_pid = -1;
    void on_sigint(int signum){
        if(vim_pid > 0){
            kill(vim_pid, SIGTERM);
            waitpid(vim_pid, NULL, 0);
        }
        printf("\nYou are pressed CTRL+C Goodbye!\n");
        exit(0);
    }

    int main(){
        printf("Welcome To IT007, I am <your_Student_ID> \n");
        signal(SIGINT, on_sigint);
        vim_pid = fork();
        if(vim_pid == 0){
            execlp("vim.tiny", "vim.tiny", "abcd.txt", NULL);
            perror("Khong the mo vim");
        }else if(vim_pid > 0){
            waitpid(vim_pid, NULL, 0);
            vim_pid = -1;
            printf("vim da dong binh thuong \n");
        }else{
            perror("fork that bai");
            exit(1);
        }
        return 0;
    }
Result:
    Welcome To IT007, I am <your_Student_ID>
    vim da dong binh thuong
```
## Bài tập 3: Multithreading với pthread
```c
Vim code:

    #include <stdio.h>
    #include <stdlib.h>
    #include <pthread.h>
    #include <unistd.h>

    void* thread_func(void* arg){
        int id = *(int*)arg;
        printf("Thread %d Dang chay .. \n", id);
        pthread_exit(NULL);
    }

    int main(){
        pthread_t tid1, tid2;
        pthread_attr_t attr;
        int id1 = 1, id2 = 2;
        size_t stacksize;
        int detachstate;
        pthread_attr_init(&attr);
        pthread_attr_getdetachstate(&attr, &detachstate);
        if(detachstate == PTHREAD_CREATE_JOINABLE)
            printf("DetachState: JOINABLE\n");

        pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_JOINABLE);
        pthread_create(&tid1, &attr, thread_func, &id1);
        pthread_join(tid1, NULL);

        pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);
        pthread_attr_setstacksize(&attr, 2*1024*1024);
        pthread_create(&tid2, &attr, thread_func, &id2);
        sleep(1);
        printf("[Main] Thread 2 chay doc lap (DETACHED).\n");

        pthread_attr_destroy(&attr);
        pthread_exit(NULL);
    }

Result:

    DetachState: JOINABLE
    [Thread 1] Dang chay ..
    [Main] Thread 1 da ket thuc.
    [Thread 2] Dang chay ..
    [Main] Thread 2 chay doc lap (DETACHED).

```
## 🥥 Bài tập 2: Process & fork()
**File:** `exercise_2.c`

```c
Vim code:

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(){
    pid_t pid;
    int num_coconuts = 17;
    pid = fork();
    if(pid==0){
        num_coconuts = 42;
        exit(0);
    }else{
        wait(NULL);
    }
    printf("I see %d coconuts!\n", num_coconuts);
    exit(0);
}

Result:
    I see 17 coconuts!
```