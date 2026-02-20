*This project has been created as part of the 42 curriculum by aysdurma.*

## Description

The aim of this project is to create a function that returns a line read from a file descriptor.
It introduces an important concept in C programming: **static variables**, allowing the function to retain state between successive calls. This highly useful utility makes file and standard input reading significantly easier in future projects.

## Instructions

### Compilation

Because the function relies on the `read()` system call, it uses a macro `BUFFER_SIZE` to determine how many bytes to read per call.

You can compile it alongside your own source files:
```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c
```
*(You can modify the `BUFFER_SIZE` value as needed in compilation, but it defaults to `42` within the header file if not defined).*

### Usage Example
If you want to use the function, simply include the header in your `.c` files:

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int     fd;
    char    *line;

    fd = open("test.txt", O_RDONLY);
    if (fd < 0)
        return (1);
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line); // Don't forget to free the string!
    }
    close(fd);
    return (0);
}
```

## Setup and Architecture Considerations

### Algorithm Justification
The chosen algorithm heavily depends on a static string, referred to as `left_str` (or the remainder). When `get_next_line()` is called:

1. **Read & Store (`ft_read_to_left_str`)**:
   It iteratively reads `BUFFER_SIZE` bytes from the given `fd` and concatenates them to `left_str` using `ft_strjoin`.
   The loop stops either when read fails (returns `0` or `-1`), or when a newline character `\n` is found in the current state of `left_str`.

2. **Extract Line (`ft_get_line`)**:
   Once reading is stopped, it isolates the string strictly up to and including the first `\n` encountered, copies it into a newly allocated string (`line`), and terminates it with `\0`.

3. **Update Remainder (`ft_new_left_str`)**:
   It extracts whatever remains in `left_str` *after* the `\n` character, assigns it into a newly allocated space, and frees the old `left_str`. The updated buffer is persisted via the `static` declaration in the main function to be utilized in the subsequent invocation.

Memory cleanup is robustly implemented to ensure that unneeded character sequences and dynamically allocated temporal blocks evaluate to `NULL` to avoid potential memory leaks upon unexpected read interruptions.

## Resources
- [42 Subject PDF Instructions]
- Usage of AI: AI was utilized as a brainstorming, analyzing and code generation tool regarding best coding practices, Norminette alignment, and leak prevention. It helped organize the `malloc` failure edge cases and draft the overall README layout while strictly enforcing learning outcomes (such as static variables utilization).
