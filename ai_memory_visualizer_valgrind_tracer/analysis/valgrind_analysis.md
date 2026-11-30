# Valgrind and AI Memory Tracer

## 1. Methodology

The programs were compiled using the provided Makefile
with debugging information enabled.

Valgrind version: 3.18.1

The following commands were used:

    valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./aliasing_example

    valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./heap_example

The results were compared with the source code and
the memory maps documented in memory_maps.md.

The original source code was not modified.

## 2. Aliasing Example

### Valgrind Summary

- Total allocations: 2
- Total frees: 2
- Total allocated memory: 4116 bytes
- Memory in use at exit: 0 bytes
- Invalid reads: 2
- Invalid writes: 1
- Memory leaks: 0
- Error summary: 3 errors from 3 contexts

### Memory Allocation and Lifetime

At line 12, make_numbers allocates an array:

    arr = (int *)malloc((size_t)n * sizeof(int));

The function is called from main at line 30.

The allocation contains five integers and occupies
20 bytes on the tested system.

The initialized values are:

    [0, 11, 22, 33, 44]

At line 34:

    b = a;

Both pointers reference the same allocated object.

Memory map before deallocation:

    Stack:
        a = 0x4a8d080
        b = 0x4a8d080
        n = 5

    Heap:
        H1 = [0, 11, 22, 33, 44]

At line 38:

    free(a);

The lifetime of H1 ends.

Both a and b become dangling pointers because they
previously referenced the same allocation.

The pointer variables themselves remain alive until
main returns, but their pointer values become
indeterminate.

### Error 1: Invalid Read at Line 42

Valgrind reported:

    Invalid read of size 4
    main (aliasing_example.c:42)
    Address 0x4a8d088 is 8 bytes inside
    a block of size 20 free'd

Source statement:

    printf("  reading b[2]=%d\n", b[2]);

The expression accesses the third integer of H1.

The address offset is:

    2 * sizeof(int) = 8 bytes

The allocation was created at line 12 and freed
at line 38.

This is a heap use-after-free read.

Although Valgrind execution displayed the value 22,
the access is invalid because the object's lifetime
has already ended.

### Error 2: Invalid Write at Line 44

Valgrind reported:

    Invalid write of size 4
    main (aliasing_example.c:44)
    Address 0x4a8d08c is 12 bytes inside
    a block of size 20 free'd

Source statement:

    b[3] = 1234;

The statement attempts to modify the fourth integer
of the deallocated array.

The address offset is:

    3 * sizeof(int) = 12 bytes

This is a heap use-after-free write.

Writing to the former allocation does not recreate
the object or restore its lifetime.

The write may corrupt memory or allocator metadata.

### Error 3: Invalid Read at Line 45

Valgrind reported:

    Invalid read of size 4
    main (aliasing_example.c:45)
    Address 0x4a8d08c is 12 bytes inside
    a block of size 20 free'd

Source statement:

    printf("  wrote b[3]=%d\n", b[3]);

This statement reads the same deallocated location
that was previously written at line 44.

The displayed value was 1234.

However, observing that value does not establish
that the memory access was valid.

This is another heap use-after-free read.

### Memory Map After free(a)

    Stack:
        a: dangling pointer
        b: dangling pointer
        n = 5

    Former heap allocation H1:
        Base address: 0x4a8d080
        Size: 20 bytes
        Status: deallocated

    Invalid accesses:
        b[2]: 0x4a8d088
        b[3]: 0x4a8d08c

Both addresses are inside the former allocation.

The problem is not an out-of-bounds index.
The problem is that the allocation no longer exists
as a live C object.

### Memory Leak Analysis

Valgrind reported:

    All heap blocks were freed -- no leaks are possible

The program does not leak memory in this execution.

However, the absence of leaks does not mean that
the program is memory-safe.

Deallocation occurred, but subsequent accesses
violated the lifetime of the allocated object.

### AI Explanation and Correction

An incomplete AI interpretation would be that an
invalid memory access occurs because the array
index is outside its allocated bounds.

This explanation is incorrect for this program.

Both index 2 and index 3 are within the original
five-element array.

Valgrind explicitly identifies the addresses as
being inside a previously freed block.

The actual cause is use-after-free, not an
out-of-bounds access.

The source code confirms that free(a) at line 38
occurs before all three reported invalid accesses.

The previous normal execution produced 646156282
when reading b[2], while the Valgrind execution
produced 22.

This difference demonstrates that undefined
behavior cannot be validated by the printed value.

An earlier AI explanation also focused on the three
dereferences without discussing the evaluation of b
when printing its address at line 40.

After deallocation, the pointer value is
indeterminate under the C object lifetime rules.
Valgrind did not report an error at line 40, but
that does not establish that every use of the
pointer value is valid.

## 3. Heap Example

### Valgrind Summary

- Total allocations: 5
- Total frees: 4
- Total allocated memory: 4138 bytes
- Memory in use at exit: 6 bytes in 1 block
- Definitely lost: 6 bytes in 1 block
- Indirectly lost: 0 bytes
- Possibly lost: 0 bytes
- Still reachable: 0 bytes
- Error summary: 1 error from 1 context

### Allocation Trace

Valgrind reported:

    6 bytes in 1 blocks are definitely lost

Allocation trace:

    malloc
    person_new (heap_example.c:21)
    main (heap_example.c:51)

At line 51:

    alice = person_new("Alice", 30);

The function allocates a Person structure at
line 14 and a separate character array at line 21.

The character array requires six bytes:

    'A', 'l', 'i', 'c', 'e', '\0'

At line 52:

    bob = person_new("Bob", 41);

Two more application allocations are created.

Bob's name requires four bytes, including the
null terminator.

### Memory Map Before Deallocation

    Stack:
        alice -> H1
        bob   -> H3

    Heap:
        H1: Person at 0x4a8d080
            age = 30
            name -> H2

        H2: Character array at 0x4a8d0d0
            "Alice"
            Size: 6 bytes

        H3: Person at 0x4a8d120
            age = 41
            name -> H4

        H4: Character array at 0x4a8d170
            "Bob"
            Size: 4 bytes

These four addresses represent independent
application heap allocations.

The total of five allocations reported by Valgrind
also includes an additional allocation outside
these four explicit application allocations,
likely associated with standard library I/O.

### Bob's Deallocation

At line 66:

    free(bob->name);

This releases H4, the character array.

At line 67:

    free(bob);

This releases H3, the Person structure.

Both of Bob's allocations are correctly released.

### Alice's Memory Leak

At line 69:

    person_free_partial(alice);

The function contains the following statement
at line 41:

    free(p);

This releases only H1, the Person structure.

It does not release H2, the character array
containing Alice's name.

The owning pointer stored in the structure is lost
when the structure is deallocated.

Memory map after cleanup:

    H1: Freed
    H2: Still allocated, 6 bytes, ownership lost
    H3: Freed
    H4: Freed

The name allocation remains allocated until
program termination without a corresponding free.

### Error Classification

Error type:

    Definitely lost memory leak due to lost ownership.

The leaked object is the six-byte character array,
not the Person structure.

Valgrind classifies the block as definitely lost
because it cannot find a usable pointer to the
allocated block at program exit.

The leak is not a use-after-free error because
the character array itself was never freed.

### AI Explanation and Correction

A possible incorrect AI interpretation is that
the leaked object is the entire Person structure.

The allocation trace disproves this explanation.

Valgrind identifies line 21 as the allocation site:

    p->name = (char *)malloc(len + 1);

The Person structure is allocated at line 14
and released at line 41.

Therefore, the leaked object is Alice's separately
allocated name, which occupies six bytes.

Freeing a structure does not recursively free
other allocations referenced by its members.

The earlier memory map predicted a six-byte leak
from the source code.

The Valgrind output confirms that prediction
for this successful allocation path.

### Potential Correction

Although modifying the source is not required,
complete cleanup would release the name before
releasing its containing structure:

    free(p->name);
    free(p);

The original source code was left unchanged
because the purpose of this task is analysis.

## 4. Uninitialized Memory Analysis

No uninitialized memory warnings were reported
during either Valgrind execution.

The integer array is initialized by the loop
at lines 16-17 of aliasing_example.c.

The character arrays are initialized at lines
28-30 of heap_example.c.

The Person age member is initialized at line 32.

The reported issues concern object lifetime
violations and lost allocation ownership.

The absence of uninitialized memory warnings
applies to the observed execution paths and does
not prove the absence of all possible errors.

## 5. Comparison With Previous Memory Maps

| Program | Source-based prediction | Valgrind result |
|---|---|---|
| aliasing_example | Use-after-free | 3 invalid accesses |
| aliasing_example | No memory leak | 0 bytes in use at exit |
| heap_example | Lost name allocation | 6 bytes definitely lost |
| heap_example | Separate allocations | Allocation trace confirms name allocation |

The runtime evidence supports the main conclusions
documented in memory_maps.md.

## 6. Final Error Summary

| Program | Line | Error | Affected object |
|---|---|---|---|
| aliasing_example.c | 42 | Invalid read of size 4 | Freed array element 2 |
| aliasing_example.c | 44 | Invalid write of size 4 | Freed array element 3 |
| aliasing_example.c | 45 | Invalid read of size 4 | Freed array element 3 |
| heap_example.c | 21 | Definitely lost 6 bytes | Alice's name |

## 7. Conclusion

Valgrind connects runtime diagnostics to concrete
memory operations.

The aliasing example demonstrates that releasing
a shared allocation invalidates subsequent access
through all aliases.

The heap example demonstrates that freeing a
structure without freeing its separately allocated
members can cause a memory leak.

Successful execution does not prove memory safety.

AI-generated explanations must be checked against
allocation traces, source code, object lifetimes,
and observed runtime evidence.
