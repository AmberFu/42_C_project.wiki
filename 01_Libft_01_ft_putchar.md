因為在 42 project 中不能使用 printf，因此要回到最基本的 **write** 將結果顯示到 **standard output (text terminal, [file descriptor](https://en.wikipedia.org/wiki/File_descriptor) is 1)** 上，並且此方法只印出字元。

> write function: [`man 2 write`](https://linux.die.net/man/2/write)
>

### write function - `ssize_t **write**(int fd, const void *buf, size_t count);`

> int fd: file descriptor, 1 is std out
>
> const void *buf: 先忽略 const void ，*buf 是 pointer, 因此 char c 必須使用 & 取址方式傳入記憶體位址
>
> size_t count: 因為此 function 只印一個字元，所以放 1 。size_t 即 unsigned int 。
>

### ft_putchar function - `void	ft_putchar(char c);`

> 這裡的 void 是不需要回傳值的意思，若是 [void type](https://en.wikipedia.org/wiki/Void_type) 則是 empty data type 的意思
>

```c
#include <unistd.h>

void	ft_putchar(char c)
{
	write(1, &c, 1);
}
```

**測試的 main.c:**

```c
int main()
{
    ft_putchar('a');
    return (0);
}
```