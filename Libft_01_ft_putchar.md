因為在 42 project 中不能使用 printf，因此要回到最基本的 **write** 將結果顯示到 **standard output (text terminal, [file descriptor](https://en.wikipedia.org/wiki/File_descriptor) 1)** 上，並且此方法只印出字元。

> write function: [`man 2 write`](https://linux.die.net/man/2/write)
>
> [Standard Output](https://en.wikipedia.org/wiki/Standard_streams): text terminal, [file descriptor](https://en.wikipedia.org/wiki/File_descriptor) is 1
>

```c
#include <unistd.h>

void	ft_putchar(char c)
{
	write(1, &c, 1);
}
```