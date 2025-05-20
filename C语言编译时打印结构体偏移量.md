test.c

```c
#include <stddef.h>

#define PRINT_OFFSET(A, B) char (*__offset_of_##B)[sizeof(char[offsetof(struct A, B)])] = 1;

struct MyStruct {
	int a;
	char b;
	double c;
};


PRINT_OFFSET(MyStruct, a)
PRINT_OFFSET(MyStruct, b)
PRINT_OFFSET(MyStruct, c)


#error "DUMP end"

```

```bash
gcc test.c
```

```
test.c:3:91: warning: initialization of ‘char (*)[]’ from ‘int’ makes pointer from integer without a cast [-Wint-conversion]
 #define PRINT_OFFSET(A, B) char (*__offset_of_##B)[sizeof(char[offsetof(struct A, B)])] = 1;
                                                                                           ^
test.c:12:1: note: in expansion of macro ‘PRINT_OFFSET’
 PRINT_OFFSET(MyStruct, a)
 ^~~~~~~~~~~~
test.c:3:91: warning: initialization of ‘char (*)[4]’ from ‘int’ makes pointer from integer without a cast [-Wint-conversion]
 #define PRINT_OFFSET(A, B) char (*__offset_of_##B)[sizeof(char[offsetof(struct A, B)])] = 1;
                                                                                           ^
test.c:13:1: note: in expansion of macro ‘PRINT_OFFSET’
 PRINT_OFFSET(MyStruct, b)
 ^~~~~~~~~~~~
test.c:3:91: warning: initialization of ‘char (*)[8]’ from ‘int’ makes pointer from integer without a cast [-Wint-conversion]
 #define PRINT_OFFSET(A, B) char (*__offset_of_##B)[sizeof(char[offsetof(struct A, B)])] = 1;
                                                                                           ^
test.c:14:1: note: in expansion of macro ‘PRINT_OFFSET’
 PRINT_OFFSET(MyStruct, c)
 ^~~~~~~~~~~~
test.c:17:2: error: #error "DUMP end"
 #error "DUMP end"
  ^~~~~
```