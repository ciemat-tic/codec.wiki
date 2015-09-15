This is a simple tutorial on how to create a system library and a system call that employs it. Useful for testing purposes.

#####Codes
- library code: libsupermanue.c
```c
[root@localhost supermanue]# more libsupermanue.c 
#include <stdio.h>
void soy(char* name)
{
  char* greatName = "supermanue";
  printf("\n");
  if (strcmp(name, greatName) == 0) {
        printf("Enhorabuena, eres dios\n");
  } else {
        printf ("Eres escoria\n");
  }
}
```

- System call code: soy.c
```c
#include <stdio.h>
void soy(char*);

int main(int argc, char *argv[])
{
   if (argc == 1){
	printf("\n");
	printf ("Soy... ¿Quien?\n");
	return 1;
  }
   char* name = argv[1];
   soy(name);

   return 0;
}
```

#####Steps

Compile and install system library
```bash
gcc -Wall -fPIC -c *.c
gcc -shared -Wl,-soname,libsupermanue.o.1 -o libsupermanue.so.1.0 *o

#install it
mv libsupermanue.so.1.0 /usr/lib64/
ln -s /usr/lib64/libsupermanue.so.1.0 /usr/lib64/libsupermanue.so
ln -s /usr/lib64/libsupermanue.so.1.0 /usr/lib64/libsupermanue.so.1
```

Create and install system command
```bash
gcc -Wall -L/usr/lib64 soy.c -lsupermanue -o soy
mv soy /bin
```

#####Test

Check for correct linkage
```bash
ldd soy
```

Test
```bash
soy
soy supermanue
soy otra persona
```


#####More info
All this information has been extracted from http://www.yolinux.com/TUTORIALS/LibraryArchives-StaticAndDynamic.html