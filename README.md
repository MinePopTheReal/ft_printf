*This project has been created as part of the 42 curriculum by tmalpert*

<p align="center">
  <img src="docs/assets/ft_printf.png" alt="ft_printf" width="100%">
</p>

## Description

The goal of **ft_printf** is to reproduce the behavior of the libc `printf` function: managing formatted output from a string and interpreting conversion specifiers. It handles `csduixXp%`:
- %c : character
- %s : string
- %d / %i : signed decimal integer
- %u : unsigned decimal integer
- %x / %X : hexadecimal integer (lowercase / uppercase)
- %p : pointer address
- %% : percent sign

This project is part of the 42 core curriculum and focuses on variadic functions (`va_list`, `va_start`, `va_arg`, `va_end`) and code organization.

> Bonuses are not implemented. To comply with the 42 Norm, several variables are grouped into a single structure to avoid exceeding the function parameter limit.

## Instructions

**1/ Clone the repository:**
```bash
git clone <repository_url>
```

**2/ Build:**
```bash
make        # builds the static library libftprintf.a
make clean  # removes object files generated during compilation
make fclean # removes object files and the library
make re     # full rebuild (fclean + all)
```

**3/ Usage**

Link the library to your program:
```bash
cc main.c -L. -lftprintf
```

Example:
```c
ft_printf("This is a test: %s\n", "Hello world!");
ft_printf("This is another test: %s %d %%\n", "Hello world!", 10);
```
Output:
```
This is a test: Hello world!
This is another test: Hello world! 10 %
```

>## Disclaimer
>This project was carried out as part of the core curriculum at 42 school. It is not intended to be perfect, but rather to illustrate my level and progress at this stage of my journey at 42 school.