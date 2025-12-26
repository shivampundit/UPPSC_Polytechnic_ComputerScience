# Chapter 03: Parallel Programming Models

## 3.1 Overview of Parallel Programming Models

### 3.1.1 Introduction

**Parallel Programming Model**: Abstract representation of how parallel computation is expressed and executed.

**Key Aspects:**
1. **How parallelism is expressed**: Explicit vs implicit
2. **How processes/threads communicate**: Shared memory vs message passing
3. **How work is distributed**: Data parallel vs task parallel
4. **Level of abstraction**: Low-level (threads) vs high-level (directives)

**Classification:**

**By Memory Model:**
- **Shared Memory**: Threads, OpenMP, Java threads
- **Distributed Memory**: MPI, PGAS languages
- **Hybrid**: OpenMP + MPI

**By Parallelism Type:**
- **Data Parallel**: Same operation on different data (SIMD style)
- **Task Parallel**: Different operations on same or different data

**Programming Model vs Architecture:**
- Shared memory model can run on distributed memory (software shared memory)
- MPI can run on shared memory systems
- Model is abstraction; architecture is hardware implementation

### 3.1.2 Challenges in Parallel Programming

**1. Decomposition**
- Dividing problem into parallel tasks
- Finding sufficient parallelism
- Balancing task sizes

**2. Communication**
- Coordinating between parallel tasks
- Minimizing overhead
- Avoiding bottlenecks

**3. Synchronization**
- Coordinating execution order
- Mutual exclusion (locks, critical sections)
- Barriers (wait for all tasks)

**4. Load Balancing**
- Ensuring all processors have equal work
- Static vs dynamic distribution
- Handling irregular workloads

**5. Race Conditions**
- Multiple threads accessing shared data
- Non-deterministic results
- Requires synchronization

**6. Deadlocks**
- Circular waiting for resources
- Prevention strategies needed

## 3.2 POSIX Threads (Pthreads)

### 3.2.1 Overview

**Definition**: POSIX standard for thread creation and management in C/C++.

**Key Concepts:**
- **Thread**: Lightweight process, shares address space
- **Shared Memory**: All threads see same variables
- **Explicit**: Programmer manages everything

**Thread vs Process:**

| Aspect | Process | Thread |
|--------|---------|--------|
| **Memory** | Separate address space | Shared address space |
| **Creation Cost** | Expensive (~ms) | Cheap (~μs) |
| **Context Switch** | Slow | Fast |
| **Communication** | IPC (pipes, sockets) | Shared variables |
| **Independence** | Independent | Share resources |

### 3.2.2 Basic Thread Operations

**1. Thread Creation:**
```c
#include <pthread.h>

void* thread_function(void* arg) {
    // Thread code here
    int* id = (int*)arg;
    printf("Thread %d\n", *id);
    return NULL;
}

int main() {
    pthread_t thread;
    int id = 1;
    
    // Create thread
    pthread_create(&thread, NULL, thread_function, &id);
    
    // Wait for thread to finish
    pthread_join(thread, NULL);
    
    return 0;
}
```

**Function Signatures:**
```c
int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                   void *(*start_routine)(void*), void *arg);

int pthread_join(pthread_t thread, void **retval);

void pthread_exit(void *retval);

pthread_t pthread_self(void);
```

**2. Multiple Threads Example:**
```c
#define NUM_THREADS 4

void* compute(void* arg) {
    long tid = (long)arg;
    printf("Thread %ld computing\n", tid);
    // Do work here
    pthread_exit(NULL);
}

int main() {
    pthread_t threads[NUM_THREADS];
    long t;
    
    for(t = 0; t < NUM_THREADS; t++) {
        pthread_create(&threads[t], NULL, compute, (void*)t);
    }
    
    for(t = 0; t < NUM_THREADS; t++) {
        pthread_join(threads[t], NULL);
    }
    
    return 0;
}
```

### 3.2.3 Synchronization Primitives

#### A. Mutex (Mutual Exclusion)

**Purpose**: Protect shared resources from concurrent access.

**Operations:**
```c
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;

pthread_mutex_lock(&mutex);
// Critical section (only one thread at a time)
pthread_mutex_unlock(&mutex);

// Non-blocking try
if (pthread_mutex_trylock(&mutex) == 0) {
    // Got lock
    pthread_mutex_unlock(&mutex);
}
```

**Example: Thread-Safe Counter:**
```c
int counter = 0;
pthread_mutex_t counter_mutex = PTHREAD_MUTEX_INITIALIZER;

void* increment(void* arg) {
    for(int i = 0; i < 1000000; i++) {
        pthread_mutex_lock(&counter_mutex);
        counter++;  // Critical section
        pthread_mutex_unlock(&counter_mutex);
    }
    return NULL;
}
```

#### B. Condition Variables

**Purpose**: Wait for specific condition to become true.

**Pattern:**
```c
pthread_cond_t cond = PTHREAD_COND_INITIALIZER;
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;

// Waiting thread
pthread_mutex_lock(&mutex);
while (!condition) {
    pthread_cond_wait(&cond, &mutex);  // Atomically unlocks mutex and waits
}
// Condition is true
pthread_mutex_unlock(&mutex);

// Signaling thread
pthread_mutex_lock(&mutex);
condition = true;
pthread_cond_signal(&cond);  // or pthread_cond_broadcast(&cond)
pthread_mutex_unlock(&mutex);
```

**Example: Producer-Consumer:**
```c
#define BUFFER_SIZE 10
int buffer[BUFFER_SIZE];
int count = 0;
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t not_full = PTHREAD_COND_INITIALIZER;
pthread_cond_t not_empty = PTHREAD_COND_INITIALIZER;

void* producer(void* arg) {
    for(int i = 0; i < 100; i++) {
        pthread_mutex_lock(&mutex);
        while(count == BUFFER_SIZE) {
            pthread_cond_wait(&not_full, &mutex);
        }
        buffer[count++] = i;
        pthread_cond_signal(&not_empty);
        pthread_mutex_unlock(&mutex);
    }
    return NULL;
}

void* consumer(void* arg) {
    for(int i = 0; i < 100; i++) {
        pthread_mutex_lock(&mutex);
        while(count == 0) {
            pthread_cond_wait(&not_empty, &mutex);
        }
        int item = buffer[--count];
        pthread_cond_signal(&not_full);
        pthread_mutex_unlock(&mutex);
        // Process item
    }
    return NULL;
}
```

#### C. Semaphores

**Purpose**: Generalized counter for synchronization.

```c
#include <semaphore.h>

sem_t sem;
sem_init(&sem, 0, 1);  // 0 = shared between threads, 1 = initial value

sem_wait(&sem);   // Decrement (P operation)
// Critical section
sem_post(&sem);   // Increment (V operation)

sem_destroy(&sem);
```

#### D. Barriers

**Purpose**: Synchronize multiple threads at a point.

```c
pthread_barrier_t barrier;
pthread_barrier_init(&barrier, NULL, NUM_THREADS);

// In each thread:
// ... do work ...
pthread_barrier_wait(&barrier);  // Wait for all threads
// ... continue ...
```

### 3.2.4 Common Pitfalls

**1. Race Condition:**
```c
// BAD: Race condition
int balance = 100;

void* withdraw(void* arg) {
    if(balance >= 50) {
        balance -= 50;  // Another thread might execute here too!
    }
}
```

**2. Deadlock:**
```c
// BAD: Potential deadlock
pthread_mutex_t lock1, lock2;

// Thread 1
pthread_mutex_lock(&lock1);
pthread_mutex_lock(&lock2);
// ...

// Thread 2
pthread_mutex_lock(&lock2);  // Acquires in opposite order!
pthread_mutex_lock(&lock1);
// Deadlock if Thread 1 has lock1 and Thread 2 has lock2
```

**Solution**: Always acquire locks in same order.

## 3.3 OpenMP (Open Multi-Processing)

### 3.3.1 Overview

**Definition**: API for shared-memory parallel programming using compiler directives.

**Key Features:**
- **Directive-based**: `#pragma omp` directives
- **Fork-Join Model**: Master thread spawns team of threads
- **Incremental Parallelization**: Add parallelism gradually
- **Portable**: Works across compilers (GCC, Intel, MSVC)
- **High-level**: Compiler handles thread management

**Execution Model:**
```
        Main Thread
            │
    ┌───────┼───────┐  Fork
    │       │       │
  Thread  Thread  Thread
    │       │       │
    └───────┼───────┘  Join
            │
        Main Thread
```

**Compilation:**
```bash
gcc -fopenmp program.c -o program     # GCC
icc -qopenmp program.c -o program     # Intel
```

### 3.3.2 Basic Constructs

#### A. Parallel Region

**Syntax:**
```c
#pragma omp parallel [clauses]
{
    // Code executed by all threads
}
```

**Example:**
```c
#include <omp.h>
#include <stdio.h>

int main() {
    #pragma omp parallel
    {
        int tid = omp_get_thread_num();
        int nthreads = omp_get_num_threads();
        printf("Hello from thread %d of %d\n", tid, nthreads);
    }
    return 0;
}
```

**Controlling Thread Count:**
```c
omp_set_num_threads(4);  // Set 4 threads
// OR
#pragma omp parallel num_threads(4)

// OR set environment variable:
// export OMP_NUM_THREADS=4
```

#### B. Work-Sharing Constructs

**1. Parallel For:**
```c
#pragma omp parallel for
for(int i = 0; i < N; i++) {
    array[i] = compute(i);  // Iterations divided among threads
}

// Equivalent to:
#pragma omp parallel
{
    #pragma omp for
    for(int i = 0; i < N; i++) {
        array[i] = compute(i);
    }
}
```

**Schedule Clause:**
```c
// Static: Divide iterations into equal chunks at compile time
#pragma omp parallel for schedule(static)

// Static with chunk size
#pragma omp parallel for schedule(static, 100)

// Dynamic: Iterations assigned at runtime (for load balancing)
#pragma omp parallel for schedule(dynamic)

// Guided: Start with large chunks, decrease size
#pragma omp parallel for schedule(guided)

// Auto: Let compiler decide
#pragma omp parallel for schedule(auto)
```

**Example: Vector Addition:**
```c
void vector_add(float* a, float* b, float* c, int n) {
    #pragma omp parallel for
    for(int i = 0; i < n; i++) {
        c[i] = a[i] + b[i];
    }
}
```

**2. Sections:**
```c
#pragma omp parallel sections
{
    #pragma omp section
    {
        // Task 1 (executed by one thread)
        func1();
    }
    
    #pragma omp section
    {
        // Task 2 (executed by another thread)
        func2();
    }
    
    #pragma omp section
    {
        // Task 3
        func3();
    }
}
```

**3. Single:**
```c
#pragma omp parallel
{
    // All threads execute this
    do_work();
    
    #pragma omp single
    {
        // Only one thread executes this
        printf("Done with first phase\n");
    }
    
    // All threads continue here (implicit barrier)
    do_more_work();
}
```

**4. Master:**
```c
#pragma omp parallel
{
    do_work();
    
    #pragma omp master
    {
        // Only master thread (thread 0) executes this
        update_display();
    }
    // No barrier here (unlike single)
}
```

### 3.3.3 Data Environment Clauses

**Data Scope:**
- **Shared**: Variable shared by all threads (default for most variables)
- **Private**: Each thread has its own copy
- **Firstprivate**: Private + initialized with value before parallel region
- **Lastprivate**: Private + final value copied to original after loop
- **Reduction**: Each thread computes partial result, combined at end

**Examples:**

**1. Shared vs Private:**
```c
int main() {
    int a = 10;  // Shared by default
    int b = 20;
    
    #pragma omp parallel shared(a) private(b)
    {
        printf("Thread %d: a=%d (shared)\n", omp_get_thread_num(), a);
        b = omp_get_thread_num();  // Each thread has own b
        printf("Thread %d: b=%d (private)\n", omp_get_thread_num(), b);
    }
    
    // a unchanged, b unchanged (private variables not copied back)
}
```

**2. Firstprivate:**
```c
int x = 100;

#pragma omp parallel for firstprivate(x)
for(int i = 0; i < 10; i++) {
    x += i;  // Each thread starts with x=100
    printf("Thread %d, i=%d: x=%d\n", omp_get_thread_num(), i, x);
}
// x still 100 (not modified)
```

**3. Lastprivate:**
```c
int last;

#pragma omp parallel for lastprivate(last)
for(int i = 0; i < 100; i++) {
    last = i;
}
printf("last = %d\n", last);  // last = 99 (value from last iteration)
```

**4. Reduction:**
```c
// Sum of array
double sum = 0.0;
#pragma omp parallel for reduction(+:sum)
for(int i = 0; i < n; i++) {
    sum += array[i];  // Each thread computes partial sum
}
// sum contains total sum

// Reduction operators: +, *, -, &, |, ^, &&, ||, max, min
```

**Example: Dot Product:**
```c
double dot_product(double* a, double* b, int n) {
    double result = 0.0;
    
    #pragma omp parallel for reduction(+:result)
    for(int i = 0; i < n; i++) {
        result += a[i] * b[i];
    }
    
    return result;
}
```

### 3.3.4 Synchronization

**1. Critical Section:**
```c
int counter = 0;

#pragma omp parallel for
for(int i = 0; i < n; i++) {
    int local = compute(i);
    
    #pragma omp critical
    {
        counter += local;  // Only one thread at a time
    }
}
```

**Named Critical Sections:**
```c
#pragma omp critical(update_a)
{
    a++;
}

#pragma omp critical(update_b)
{
    b++;
}
// Different names allow parallel execution
```

**2. Atomic:**
```c
int counter = 0;

#pragma omp parallel for
for(int i = 0; i < n; i++) {
    #pragma omp atomic
    counter++;  // Atomic operation (faster than critical for simple ops)
}
```

**Atomic Operations:**
- `x++;`, `x--;`, `++x`, `--x`
- `x += expr`, `x *= expr`, etc.
- `x = x op expr` or `x = expr op x`

**3. Barrier:**
```c
#pragma omp parallel
{
    phase1();
    
    #pragma omp barrier  // All threads wait here
    
    phase2();
}
```

**Note**: Implicit barriers at end of:
- `parallel`
- `for`
- `sections`
- `single`

**Nowait clause** to remove implicit barrier:
```c
#pragma omp parallel
{
    #pragma omp for nowait
    for(int i = 0; i < n; i++) {
        // Work
    }
    // No barrier here, threads continue
    
    do_other_work();
}
```

### 3.3.5 Tasks (OpenMP 3.0+)

**Purpose**: Irregular parallelism, recursive algorithms, task graphs.

**Syntax:**
```c
#pragma omp parallel
{
    #pragma omp single
    {
        for(int i = 0; i < n; i++) {
            #pragma omp task
            {
                process(work[i]);  // Each iteration is a task
            }
        }
        #pragma omp taskwait  // Wait for all tasks
    }
}
```

**Example: Fibonacci (Recursive):**
```c
int fib(int n) {
    if(n < 2) return n;
    
    int x, y;
    #pragma omp task shared(x)
    x = fib(n-1);
    
    #pragma omp task shared(y)
    y = fib(n-2);
    
    #pragma omp taskwait
    return x + y;
}

int main() {
    int result;
    #pragma omp parallel
    {
        #pragma omp single
        result = fib(30);
    }
    printf("fib(30) = %d\n", result);
}
```

### 3.3.6 Example: Matrix Multiplication

```c
void matrix_multiply(double** A, double** B, double** C, int N) {
    #pragma omp parallel for collapse(2) schedule(static)
    for(int i = 0; i < N; i++) {
        for(int j = 0; j < N; j++) {
            double sum = 0.0;
            for(int k = 0; k < N; k++) {
                sum += A[i][k] * B[k][j];
            }
            C[i][j] = sum;
        }
    }
}
```

**Collapse Clause**: Collapse nested loops for better load balancing.

## 3.4 MPI (Message Passing Interface)

### 3.4.1 Overview

**Definition**: Standard for distributed-memory parallel programming via message passing.

**Key Characteristics:**
- **Distributed Memory**: Each process has private memory
- **Explicit Communication**: Send/receive messages
- **Scalability**: Millions of processes
- **SPMD Model**: Single Program, Multiple Data

**MPI Implementations:**
- **MPICH**: Argonne National Lab
- **Open MPI**: Open source, widely used
- **Intel MPI**: Optimized for Intel systems
- **MVAPICH**: Optimized for InfiniBand

**Compilation and Execution:**
```bash
mpicc program.c -o program      # Compile
mpiexec -n 4 ./program          # Run with 4 processes
# OR
mpirun -np 4 ./program
```

### 3.4.2 Basic Structure

```c
#include <mpi.h>
#include <stdio.h>

int main(int argc, char** argv) {
    int rank, size;
    
    // Initialize MPI
    MPI_Init(&argc, &argv);
    
    // Get process rank
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    
    // Get total number of processes
    MPI_Comm_size(MPI_COMM_WORLD, &size);
    
    printf("Hello from process %d of %d\n", rank, size);
    
    // Finalize MPI
    MPI_Finalize();
    
    return 0;
}
```

**Key Functions:**
- `MPI_Init()`: Initialize MPI environment
- `MPI_Comm_rank()`: Get process identifier (0 to size-1)
- `MPI_Comm_size()`: Get number of processes
- `MPI_Finalize()`: Clean up MPI

**Communicator**: Group of processes that can communicate. `MPI_COMM_WORLD` includes all processes.

### 3.4.3 Point-to-Point Communication

#### A. Blocking Send/Receive

**MPI_Send:**
```c
int MPI_Send(const void* buf, int count, MPI_Datatype datatype,
             int dest, int tag, MPI_Comm comm);
```

**MPI_Recv:**
```c
int MPI_Recv(void* buf, int count, MPI_Datatype datatype,
             int source, int tag, MPI_Comm comm, MPI_Status* status);
```

**Parameters:**
- `buf`: Data buffer
- `count`: Number of elements
- `datatype`: MPI_INT, MPI_FLOAT, MPI_DOUBLE, etc.
- `dest/source`: Rank of destination/source process
- `tag`: Message identifier (for matching)
- `comm`: Communicator (usually MPI_COMM_WORLD)

**Example: Send/Receive Between Two Processes:**
```c
int rank;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);

if(rank == 0) {
    int data = 42;
    MPI_Send(&data, 1, MPI_INT, 1, 0, MPI_COMM_WORLD);
    printf("Process 0 sent %d to process 1\n", data);
}
else if(rank == 1) {
    int data;
    MPI_Status status;
    MPI_Recv(&data, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, &status);
    printf("Process 1 received %d from process 0\n", data);
}
```

**Ring Communication:**
```c
int rank, size, data;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);

int next = (rank + 1) % size;
int prev = (rank - 1 + size) % size;

if(rank == 0) {
    data = 100;
}

// Pass data around ring
MPI_Send(&data, 1, MPI_INT, next, 0, MPI_COMM_WORLD);
MPI_Recv(&data, 1, MPI_INT, prev, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);

printf("Process %d received %d\n", rank, data);
```

#### B. Non-Blocking Communication

**Purpose**: Overlap communication and computation.

**Functions:**
```c
int MPI_Isend(const void* buf, int count, MPI_Datatype datatype,
              int dest, int tag, MPI_Comm comm, MPI_Request* request);

int MPI_Irecv(void* buf, int count, MPI_Datatype datatype,
              int source, int tag, MPI_Comm comm, MPI_Request* request);

int MPI_Wait(MPI_Request* request, MPI_Status* status);
int MPI_Test(MPI_Request* request, int* flag, MPI_Status* status);
```

**Example:**
```c
int rank, data = 0;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Request request;

if(rank == 0) {
    data = 42;
    MPI_Isend(&data, 1, MPI_INT, 1, 0, MPI_COMM_WORLD, &request);
    // Do other work while send is in progress
    compute();
    // Wait for send to complete
    MPI_Wait(&request, MPI_STATUS_IGNORE);
}
else if(rank == 1) {
    MPI_Irecv(&data, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, &request);
    // Do other work
    compute();
    // Wait for receive to complete
    MPI_Wait(&request, MPI_STATUS_IGNORE);
}
```

#### C. MPI Datatypes

**Basic Types:**
- `MPI_CHAR`, `MPI_SHORT`, `MPI_INT`, `MPI_LONG`, `MPI_LONG_LONG`
- `MPI_FLOAT`, `MPI_DOUBLE`, `MPI_LONG_DOUBLE`
- `MPI_BYTE` (raw bytes)

**Derived Datatypes** (for structs, non-contiguous data):
```c
// Example: Send every other element of array
MPI_Datatype strided_type;
MPI_Type_vector(count, 1, 2, MPI_INT, &strided_type);
MPI_Type_commit(&strided_type);

MPI_Send(array, 1, strided_type, dest, tag, MPI_COMM_WORLD);

MPI_Type_free(&strided_type);
```

### 3.4.4 Collective Communication

**Properties:**
- Involve all processes in communicator
- Must be called by all processes
- Implicitly synchronized

#### A. Broadcast

**Definition**: Root sends same data to all processes.

```c
int MPI_Bcast(void* buffer, int count, MPI_Datatype datatype,
              int root, MPI_Comm comm);
```

**Example:**
```c
int rank, data;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);

if(rank == 0) {
    data = 100;  // Root has data
}

MPI_Bcast(&data, 1, MPI_INT, 0, MPI_COMM_WORLD);

printf("Process %d: data = %d\n", rank, data);  // All have 100
```

**Diagram:**
```
Before:        After:
Rank 0: [100]  Rank 0: [100]
Rank 1: [?]    Rank 1: [100]
Rank 2: [?]    Rank 2: [100]
Rank 3: [?]    Rank 3: [100]
```

#### B. Reduce

**Definition**: Combine data from all processes using operation (sum, max, min, etc.).

```c
int MPI_Reduce(const void* sendbuf, void* recvbuf, int count,
               MPI_Datatype datatype, MPI_Op op, int root, MPI_Comm comm);
```

**Operations:**
- `MPI_SUM`, `MPI_PROD`
- `MPI_MAX`, `MPI_MIN`
- `MPI_LAND` (logical AND), `MPI_LOR` (logical OR)
- `MPI_BAND` (bitwise AND), `MPI_BOR` (bitwise OR)

**Example: Summing Values:**
```c
int rank, size, local_value, global_sum;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);

local_value = rank + 1;  // 1, 2, 3, 4 for 4 processes

MPI_Reduce(&local_value, &global_sum, 1, MPI_INT, MPI_SUM, 0, MPI_COMM_WORLD);

if(rank == 0) {
    printf("Global sum = %d\n", global_sum);  // 1+2+3+4 = 10
}
```

**Diagram:**
```
Rank 0: [1] ─┐
Rank 1: [2] ─┼─→ SUM → Rank 0: [10]
Rank 2: [3] ─┤
Rank 3: [4] ─┘
```

#### C. Allreduce

**Definition**: Reduce, but result available to all processes.

```c
int MPI_Allreduce(const void* sendbuf, void* recvbuf, int count,
                  MPI_Datatype datatype, MPI_Op op, MPI_Comm comm);
```

**Example:**
```c
int local_value = rank + 1;
int global_sum;

MPI_Allreduce(&local_value, &global_sum, 1, MPI_INT, MPI_SUM, MPI_COMM_WORLD);

printf("Process %d: global sum = %d\n", rank, global_sum);  // All print 10
```

#### D. Gather

**Definition**: Collect data from all processes to root.

```c
int MPI_Gather(const void* sendbuf, int sendcount, MPI_Datatype sendtype,
               void* recvbuf, int recvcount, MPI_Datatype recvtype,
               int root, MPI_Comm comm);
```

**Example:**
```c
int rank, size;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);

int local_value = rank * 10;
int* gathered = NULL;

if(rank == 0) {
    gathered = (int*)malloc(size * sizeof(int));
}

MPI_Gather(&local_value, 1, MPI_INT, gathered, 1, MPI_INT, 0, MPI_COMM_WORLD);

if(rank == 0) {
    printf("Gathered: ");
    for(int i = 0; i < size; i++) {
        printf("%d ", gathered[i]);  // 0 10 20 30
    }
    printf("\n");
    free(gathered);
}
```

**Diagram:**
```
Rank 0: [0]  ─┐
Rank 1: [10] ─┼─→ Rank 0: [0, 10, 20, 30]
Rank 2: [20] ─┤
Rank 3: [30] ─┘
```

#### E. Scatter

**Definition**: Distribute data from root to all processes.

```c
int MPI_Scatter(const void* sendbuf, int sendcount, MPI_Datatype sendtype,
                void* recvbuf, int recvcount, MPI_Datatype recvtype,
                int root, MPI_Comm comm);
```

**Example:**
```c
int rank, size;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);

int* data = NULL;
if(rank == 0) {
    data = (int*)malloc(size * sizeof(int));
    for(int i = 0; i < size; i++) {
        data[i] = i * 100;  // 0, 100, 200, 300
    }
}

int local_data;
MPI_Scatter(data, 1, MPI_INT, &local_data, 1, MPI_INT, 0, MPI_COMM_WORLD);

printf("Process %d received %d\n", rank, local_data);

if(rank == 0) free(data);
```

**Diagram:**
```
Rank 0: [0, 100, 200, 300] ─→ Rank 0: [0]
                            ─→ Rank 1: [100]
                            ─→ Rank 2: [200]
                            ─→ Rank 3: [300]
```

#### F. Allgather

**Definition**: Gather, but result available to all.

```c
int MPI_Allgather(const void* sendbuf, int sendcount, MPI_Datatype sendtype,
                  void* recvbuf, int recvcount, MPI_Datatype recvtype,
                  MPI_Comm comm);
```

#### G. Collective Operations Summary

| Operation | Input | Output | Use Case |
|-----------|-------|--------|----------|
| **Broadcast** | Root has data | All have data | Distribute parameters |
| **Reduce** | All have data | Root has result | Compute global sum/max |
| **Allreduce** | All have data | All have result | Global sum needed by all |
| **Gather** | All have piece | Root has all | Collect results |
| **Scatter** | Root has all | All have piece | Distribute work |
| **Allgather** | All have piece | All have all | Exchange data |
| **Alltoall** | All have N pieces | All have N pieces | Matrix transpose |

### 3.4.5 Example: Parallel Sum

```c
#include <mpi.h>
#include <stdio.h>

#define N 1000000

int main(int argc, char** argv) {
    int rank, size;
    MPI_Init(&argc, &argv);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);
    
    int local_n = N / size;
    int start = rank * local_n;
    int end = start + local_n;
    
    // Compute local sum
    long long local_sum = 0;
    for(int i = start; i < end; i++) {
        local_sum += i;
    }
    
    // Reduce to global sum
    long long global_sum = 0;
    MPI_Reduce(&local_sum, &global_sum, 1, MPI_LONG_LONG, MPI_SUM, 0, MPI_COMM_WORLD);
    
    if(rank == 0) {
        printf("Sum of 0 to %d = %lld\n", N-1, global_sum);
    }
    
    MPI_Finalize();
    return 0;
}
```

### 3.4.6 Performance Considerations

**1. Message Latency:**
- Startup cost: 1-10 μs
- Minimize number of messages (send larger messages)

**2. Bandwidth:**
- Peak: 10-400 Gbps (InfiniBand)
- Large messages → better bandwidth utilization

**3. Communication vs Computation:**
- Overlap using non-blocking operations
- Balance: computation time >> communication time

**4. Collective Optimization:**
- Use native collectives (optimized by MPI library)
- Tree-based algorithms (Bcast, Reduce)
- Avoid implementing your own

## 3.5 CUDA Programming (GPU)

### 3.5.1 Overview

**CUDA**: Compute Unified Device Architecture (NVIDIA GPUs)

**Programming Model:**
- **Host**: CPU and its memory
- **Device**: GPU and its memory
- **Kernel**: Function executed on GPU
- **SIMT**: Single Instruction, Multiple Thread

**Compilation:**
```bash
nvcc program.cu -o program
```

### 3.5.2 Thread Hierarchy

**Structure:**
```
Grid
  └─ Block (0,0)     Block (0,1)     ...
       └─ Thread (0,0,0)
       └─ Thread (0,0,1)
       ...
```

**Dimensions:**
- **Grid**: 1D, 2D, or 3D array of blocks
- **Block**: 1D, 2D, or 3D array of threads (up to 1024 threads per block)

**Built-in Variables:**
- `gridDim`: Dimensions of grid (in blocks)
- `blockDim`: Dimensions of block (in threads)
- `blockIdx`: Block index within grid
- `threadIdx`: Thread index within block

**Thread ID Calculation:**
```c
// 1D
int tid = blockIdx.x * blockDim.x + threadIdx.x;

// 2D
int x = blockIdx.x * blockDim.x + threadIdx.x;
int y = blockIdx.y * blockDim.y + threadIdx.y;
```

### 3.5.3 Basic CUDA Program

**Vector Addition:**
```c
#include <stdio.h>

__global__ void vectorAdd(float* A, float* B, float* C, int N) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if(i < N) {
        C[i] = A[i] + B[i];
    }
}

int main() {
    int N = 1000000;
    size_t size = N * sizeof(float);
    
    // Allocate host memory
    float *h_A = (float*)malloc(size);
    float *h_B = (float*)malloc(size);
    float *h_C = (float*)malloc(size);
    
    // Initialize host arrays
    for(int i = 0; i < N; i++) {
        h_A[i] = i;
        h_B[i] = i * 2;
    }
    
    // Allocate device memory
    float *d_A, *d_B, *d_C;
    cudaMalloc(&d_A, size);
    cudaMalloc(&d_B, size);
    cudaMalloc(&d_C, size);
    
    // Copy data to device
    cudaMemcpy(d_A, h_A, size, cudaMemcpyHostToDevice);
    cudaMemcpy(d_B, h_B, size, cudaMemcpyHostToDevice);
    
    // Launch kernel
    int threadsPerBlock = 256;
    int blocksPerGrid = (N + threadsPerBlock - 1) / threadsPerBlock;
    vectorAdd<<<blocksPerGrid, threadsPerBlock>>>(d_A, d_B, d_C, N);
    
    // Copy result back
    cudaMemcpy(h_C, d_C, size, cudaMemcpyDeviceToHost);
    
    // Verify result
    for(int i = 0; i < 10; i++) {
        printf("C[%d] = %f\n", i, h_C[i]);
    }
    
    // Free memory
    cudaFree(d_A);
    cudaFree(d_B);
    cudaFree(d_C);
    free(h_A);
    free(h_B);
    free(h_C);
    
    return 0;
}
```

**Key Functions:**
- `__global__`: Kernel function qualifier (runs on GPU, called from host)
- `__device__`: Device function (runs on GPU, called from GPU)
- `__host__`: Host function (default, runs on CPU)
- `cudaMalloc()`: Allocate device memory
- `cudaMemcpy()`: Transfer data between host and device
- `<<<blocks, threads>>>`: Kernel launch syntax
- `cudaFree()`: Free device memory

### 3.5.4 Memory Hierarchy

**Types:**
1. **Global Memory**: Largest (16-80 GB), slowest (400-800 cycles), accessible by all threads
2. **Shared Memory**: Fast (32-164 KB per block), shared within block
3. **Registers**: Fastest, private to each thread
4. **Constant Memory**: Read-only, cached (64 KB)
5. **Texture Memory**: Read-only, cached, optimized for 2D locality

**Example Using Shared Memory:**
```c
__global__ void matrixMulShared(float* A, float* B, float* C, int N) {
    __shared__ float As[TILE_SIZE][TILE_SIZE];
    __shared__ float Bs[TILE_SIZE][TILE_SIZE];
    
    int row = blockIdx.y * TILE_SIZE + threadIdx.y;
    int col = blockIdx.x * TILE_SIZE + threadIdx.x;
    
    float sum = 0.0f;
    
    for(int t = 0; t < N/TILE_SIZE; t++) {
        // Load tile into shared memory
        As[threadIdx.y][threadIdx.x] = A[row * N + t * TILE_SIZE + threadIdx.x];
        Bs[threadIdx.y][threadIdx.x] = B[(t * TILE_SIZE + threadIdx.y) * N + col];
        __syncthreads();  // Wait for all threads to load
        
        // Compute using shared memory
        for(int k = 0; k < TILE_SIZE; k++) {
            sum += As[threadIdx.y][k] * Bs[k][threadIdx.x];
        }
        __syncthreads();  // Wait before loading next tile
    }
    
    C[row * N + col] = sum;
}
```

**`__syncthreads()`**: Barrier synchronization within a block (all threads must reach before any continue).

### 3.5.5 Optimization Tips

**1. Coalesced Memory Access:**
- Adjacent threads access adjacent memory locations
- Good: `array[threadIdx.x]`
- Bad: `array[threadIdx.x * stride]` (if stride is large)

**2. Occupancy:**
- Maximize active warps per SM
- Balance: threads per block, registers per thread, shared memory

**3. Minimize Divergence:**
- Avoid if-else where threads take different paths
- All threads in warp execute both branches if divergent

**4. Use Shared Memory:**
- Cache data accessed multiple times
- Reduce global memory accesses

## 3.6 Hybrid Programming (OpenMP + MPI)

### 3.6.1 Motivation

**Why Hybrid?**
- Modern clusters: Multi-socket nodes with many cores
- **Between nodes**: MPI (distributed memory)
- **Within node**: OpenMP (shared memory)

**Advantages:**
- Fewer MPI processes → less memory duplication
- Better cache utilization
- Reduced communication overhead

**Example Architecture:**
```
Node 0                    Node 1
┌────────────────┐        ┌────────────────┐
│ MPI Rank 0     │        │ MPI Rank 2     │
│ ┌─┬─┬─┬─┐      │        │ ┌─┬─┬─┬─┐      │
│ OpenMP threads │        │ OpenMP threads │
│ └─┴─┴─┴─┘      │        │ └─┴─┴─┴─┘      │
│                │        │                │
│ MPI Rank 1     │        │ MPI Rank 3     │
│ ┌─┬─┬─┬─┐      │        │ ┌─┬─┬─┬─┐      │
│ OpenMP threads │        │ OpenMP threads │
│ └─┴─┴─┴─┘      │        │ └─┴─┴─┴─┘      │
└────────────────┘        └────────────────┘
```

### 3.6.2 MPI Thread Safety

**Thread Support Levels:**
```c
int provided;
MPI_Init_thread(&argc, &argv, MPI_THREAD_MULTIPLE, &provided);
```

**Levels:**
- `MPI_THREAD_SINGLE`: Only one thread (no OpenMP)
- `MPI_THREAD_FUNNELED`: Multiple threads, only master calls MPI
- `MPI_THREAD_SERIALIZED`: Multiple threads, but MPI calls serialized
- `MPI_THREAD_MULTIPLE`: Fully thread-safe (any thread can call MPI anytime)

### 3.6.3 Example: Hybrid Matrix-Vector Multiply

```c
#include <mpi.h>
#include <omp.h>

int main(int argc, char** argv) {
    int rank, size, provided;
    MPI_Init_thread(&argc, &argv, MPI_THREAD_FUNNELED, &provided);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);
    
    int N = 10000;
    int local_rows = N / size;
    
    double* local_A = allocate_matrix(local_rows, N);
    double* x = allocate_vector(N);
    double* local_y = allocate_vector(local_rows);
    
    // Broadcast vector x to all processes
    MPI_Bcast(x, N, MPI_DOUBLE, 0, MPI_COMM_WORLD);
    
    // Parallel computation within node using OpenMP
    #pragma omp parallel for
    for(int i = 0; i < local_rows; i++) {
        local_y[i] = 0.0;
        for(int j = 0; j < N; j++) {
            local_y[i] += local_A[i * N + j] * x[j];
        }
    }
    
    // Gather results (only master thread calls MPI)
    double* y = NULL;
    if(rank == 0) {
        y = allocate_vector(N);
    }
    MPI_Gather(local_y, local_rows, MPI_DOUBLE, y, local_rows, MPI_DOUBLE, 0, MPI_COMM_WORLD);
    
    MPI_Finalize();
    return 0;
}
```

## 3.7 Programming Model Comparison

| Aspect | Pthreads | OpenMP | MPI | CUDA |
|--------|----------|--------|-----|------|
| **Memory Model** | Shared | Shared | Distributed | Device (separate) |
| **Abstraction** | Low | High | Medium | Medium |
| **Ease of Use** | Hard | Easy | Medium | Hard |
| **Portability** | Good | Excellent | Excellent | Limited (NVIDIA) |
| **Scalability** | Limited (single node) | Limited (single node) | Excellent | Excellent |
| **Control** | Full | Limited | Full | Full |
| **Best For** | Fine control | Loop parallelism | Clusters | Data-parallel, GPUs |
| **Performance** | Good | Good | Excellent | Excellent (suited apps) |
| **Learning Curve** | Steep | Gentle | Moderate | Steep |

**When to Use:**
- **OpenMP**: Shared-memory node, loop parallelism, incremental parallelization
- **MPI**: Distributed memory, clusters, large scale, irregular communication
- **CUDA**: GPUs, data-parallel, high throughput
- **Hybrid (OpenMP+MPI)**: Multi-node clusters with multi-core nodes
- **Pthreads**: Fine-grained control needed, not available otherwise

---

## Summary

**Key Concepts:**

1. **Programming Models**: Abstraction of parallel execution (shared memory, message passing, data parallel)

2. **Pthreads**: Low-level threads, explicit synchronization (mutexes, condition variables, barriers)

3. **OpenMP**: Directive-based, fork-join model, parallel for/sections/tasks, data environment clauses (shared, private, reduction)

4. **MPI**: Message passing, SPMD model, point-to-point (send/recv), collectives (broadcast, reduce, gather, scatter)

5. **CUDA**: GPU programming, kernel functions, thread hierarchy (grid/block/thread), memory hierarchy (global, shared, registers)

6. **Hybrid**: OpenMP for intra-node, MPI for inter-node, leverages hierarchical hardware

**Important Patterns:**
- **Data Parallel**: Same operation on different data (OpenMP parallel for, CUDA kernels)
- **Task Parallel**: Different operations (OpenMP sections/tasks, MPI with different ranks)
- **Master-Worker**: One coordinator, multiple workers
- **Pipeline**: Data flows through stages
- **Reduction**: Combine results from parallel tasks
