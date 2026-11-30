# AI Memory Visualizer - Corrected Memory Maps

## 1. Methodology

The three programs were compiled using the provided
Makefile and executed normally without Valgrind.

Programs analyzed:

- stack_example.c
- aliasing_example.c
- heap_example.c

The addresses documented below were observed during
an actual execution. They may change between runs.

Memory maps were generated with AI assistance and
checked against the source code and runtime output.

## 2. Stack Example

### Objective

Understand recursive stack frames, automatic
variables, pointer relationships, and object lifetimes.

### Observed Execution

| Depth | Marker address | Marker | Local int address | Value |
|---|---|---|---|---|
| 0 | 0x7ffda25b08a4 | 0 | 0x7ffda25b0854 | 100 |
| 1 | 0x7ffda25b0874 | 10 | 0x7ffda25b0824 | 101 |
| 2 | 0x7ffda25b0844 | 20 | 0x7ffda25b07f4 | 102 |
| 3 | 0x7ffda25b0814 | 30 | 0x7ffda25b07c4 | 103 |

### Step 1: Function Entry

main() calls walk_stack(0, 3).

Stack:
    main()
    walk_stack(depth=0, max_depth=3)
        marker = 0

Heap:
    No explicit dynamic allocations.

### Step 2: Entering dump_frame

Stack:
    main()
    walk_stack(depth=0)
        marker = 0
    dump_frame("enter", 0)
        local_int = 100
        local_buf[16] = "A"
        p_local -> local_int

The observed value of p_local is 0x7ffda25b0854,
which equals the address of local_int.

Only the first two elements of local_buf are
initialized: 'A' and the null terminator.

The remaining elements are uninitialized.

### Step 3: Recursive Calls

At maximum recursion depth, during dump_frame:

Stack:
    dump_frame("enter", 3)
        local_int = 103
        local_buf[0] = 'D'
        local_buf[1] = '\0'
        p_local -> local_int

    walk_stack(depth=3)
        marker = 30

    walk_stack(depth=2)
        marker = 20

    walk_stack(depth=1)
        marker = 10

    walk_stack(depth=0)
        marker = 0

    main()

Heap:
    No explicit dynamic allocations.

Each walk_stack invocation owns a separate marker.

Earlier dump_frame invocations have already returned.

Their automatic objects are no longer alive.

### Step 4: Recursive Unwinding

The observed exit order is:

    depth 3
    depth 2
    depth 1
    depth 0

Each exit call creates new dump_frame local objects.

The marker object remains alive until its associated
walk_stack invocation returns.

The same marker address is observed during entry
and exit at each recursive depth.

The local_int address is also reused by the entry
and exit dump_frame calls at the same depth.

### Object Lifetimes

- marker: one walk_stack invocation.
- local_int: one dump_frame invocation.
- local_buf: one dump_frame invocation.
- p_local: one dump_frame invocation.
- Function parameters: their respective invocations.
- String literals: static storage duration.

### AI Explanation and Correction

An incomplete interpretation would be that all
dump_frame local variables remain alive throughout
the recursive execution.

Correction:

dump_frame returns before walk_stack makes its
recursive call.

Therefore, previous dump_frame objects are no
longer alive when the next recursive level begins.

Only the active walk_stack frames retain their
marker objects during recursion.

The observed reuse of local_int addresses during
entry and exit does not imply continuous lifetime.

## 3. Aliasing Example

### Objective

Understand heap allocation, shared pointer values,
dangling pointers, and use-after-free.

### Step 1: Initial State

Stack:
    main()
        a = NULL
        b = NULL
        n = 5

Heap:
    No allocated integer array.

### Step 2: Allocation

make_numbers(5) allocates an array of five integers.

Stack:
    main()
        a = NULL
        b = NULL
        n = 5

    make_numbers()
        n = 5
        i = 5
        arr -> H1

Heap:
    H1 = [0, 11, 22, 33, 44]

The allocation size is 5 * sizeof(int).

It is typically 20 bytes on systems with
four-byte integers.

### Step 3: Function Return

After make_numbers returns:

Stack:
    main()
        a -> H1
        b = NULL
        n = 5

Heap:
    H1 = [0, 11, 22, 33, 44]

The automatic variable arr no longer exists.

However, its former heap allocation remains alive.

### Step 4: Pointer Aliasing

After executing b = a:

Stack:
    a = 0x558d036996b0 ----+
                           |
    b = 0x558d036996b0 ----+
                           |
                           v
Heap:
    H1 = [0, 11, 22, 33, 44]

Both pointers reference the same allocation.

Observed output:

    a[2]=22 b[2]=22

Pointer assignment does not allocate a second array.

### Step 5: Deallocation

After executing free(a):

Stack:
    a: dangling pointer
    b: dangling pointer
    n = 5

Heap:
    H1: deallocated.

The lifetime of the allocated array has ended.

The pointer variables themselves remain alive
until main returns, but their pointer values
become indeterminate.

Neither pointer is automatically assigned NULL.

The runtime displayed the former address of b:

    0x558d036996b0

This observation does not establish pointer validity.

### Step 6: Use-After-Free

Observed output:

    reading b[2]=646156282
    wrote b[3]=1234

Before free(a), b[2] contained 22.

After free(a), the observed value was 646156282.

The expression b[2] attempts to read the former
third integer of the deallocated array.

The statement b[3] = 1234 attempts to write to the
former fourth integer of the deallocated array.

The subsequent printf also reads b[3].

These operations cause undefined behavior.

The observed values are not guaranteed and may
change between executions.

Successful execution does not make these accesses
valid or restore the allocated object's lifetime.

### AI Explanation and Correction

The initial illustrative AI explanation suggested
that a freed pointer could retain its previous
address as a usable pointer value.

Correction:

The C object lifetime rules make the pointer value
indeterminate when the referenced object's lifetime
ends.

The displayed address is only an observation from
this execution, not evidence of a valid pointer.

Both a and b referenced the same allocation.
Freeing that allocation affects both aliases.

Dereferencing either pointer after deallocation
causes undefined behavior.

## 4. Heap Example

### Objective

Understand independent heap allocations, structure
members, ownership, and memory leaks.

### Step 1: Initial State

Stack:
    main()
        alice = NULL
        bob = NULL

Heap:
    No explicit allocations.

### Step 2: Creating Alice

person_new("Alice", 30) creates two allocations.

Stack during person_new:
    name -> static string literal "Alice"
    age = 30
    len = 5
    i = 5
    p -> H1

Heap:
    H1: Person structure
        name -> H2
        age = 30

    H2: ['A', 'l', 'i', 'c', 'e', '\0']

H2 occupies six bytes.

After person_new returns, its automatic variables
cease to exist while H1 and H2 remain allocated.

### Step 3: Creating Bob

Observed memory map:

Stack:
    alice -> 0x56135e16f6b0
    bob   -> 0x56135e16f6f0

Heap:
    H1: 0x56135e16f6b0
        Person structure
        age = 30
        name -> H2

    H2: 0x56135e16f6d0
        "Alice"
        6 bytes

    H3: 0x56135e16f6f0
        Person structure
        age = 41
        name -> H4

    H4: 0x56135e16f710
        "Bob"
        4 bytes

There are four independent heap allocations.

The size of each Person structure depends on
the platform and structure padding.

### Step 4: Freeing Bob

The program executes:

    free(bob->name);
    free(bob);

Heap:
    H1: alive.
    H2: alive.
    H3: deallocated.
    H4: deallocated.

Both of Bob's allocations are released correctly.

The bob variable still exists, but its former
allocated object is no longer alive.

### Step 5: Partial Deallocation of Alice

The program executes:

    person_free_partial(alice);

This function only calls free(p).

Heap:
    H1: deallocated.
    H2: still allocated (6 bytes).
    H3: deallocated.
    H4: deallocated.

The allocated copy of Alice's name remains alive,
but the program loses its owning pointer.

This results in a six-byte memory leak on the
successful allocation path.

The six-byte leak is derived from source code
analysis, not measured by Valgrind in this task.

### AI Explanation and Correction

An incorrect interpretation would be that freeing
a structure automatically frees allocations
referenced by its pointer members.

Correction:

free() releases only the allocation identified
by its argument.

Alice's structure and name are separate allocations.

Freeing H1 does not release H2.

Correct cleanup would require freeing alice->name
before freeing alice.

## 5. Runtime Validation

| Program | Observed behavior |
|---|---|
| stack_example | Recursion enters depths 0 to 3 and exits 3 to 0 |
| aliasing_example | Both pointers share the same address |
| aliasing_example | Read after free produced 646156282 |
| aliasing_example | Write after free appeared to succeed |
| heap_example | Four distinct allocation addresses were printed |

Runtime observations were compared with source code
to distinguish actual behavior from assumptions.

## 6. Conclusion

Stack objects and dynamically allocated objects
have different lifetimes.

Pointer assignment copies pointer values rather
than duplicating referenced objects.

Deallocating an object invalidates access through
all pointers that previously referenced it.

Freeing a structure does not recursively release
the allocations referenced by its members.

Memory address reuse does not imply that an old
object is still alive.

AI-generated explanations require verification
against source code and observed execution.

A program may appear to run successfully while
performing undefined memory accesses.
