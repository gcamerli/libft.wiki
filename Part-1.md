![Part 1](https://raw.githubusercontent.com/gcamerli/libft/master/images/part_1.png)

Official **[ANSI C](https://en.wikipedia.org/wiki/ANSI_C)** documentation for the **libc** functions, rewritten for the **part 1** of the **libft** project.

### **TOC**

+ [ft_memset](https://github.com/gcamerli/libft/wiki/Part-1#ft_memset)
+ [ft_bzero](https://github.com/gcamerli/libft/wiki/Part-1#ft_bzero)
+ [ft_memcpy](https://github.com/gcamerli/libft/wiki/Part-1#ft_memcpy)
+ [ft_memccpy](https://github.com/gcamerli/libft/wiki/Part-1#ft_memccpy)
+ [ft_memmove](https://github.com/gcamerli/libft/wiki/Part-1#ft_memmove)
+ [ft_memchr](https://github.com/gcamerli/libft/wiki/Part-1#ft_memchr)
+ [ft_memcmp](https://github.com/gcamerli/libft/wiki/Part-1#ft_memcmp)
+ [ft_strlen](https://github.com/gcamerli/libft/wiki/Part-1#ft_strlen)
+ [ft_strdup](https://github.com/gcamerli/libft/wiki/Part-1#ft_strdup)
+ [ft_strcpy](https://github.com/gcamerli/libft/wiki/Part-1#ft_strcpy)
+ [ft_strncpy](https://github.com/gcamerli/libft/wiki/Part-1#ft_strncpy)
+ [ft_strcat](https://github.com/gcamerli/libft/wiki/Part-1#ft_strcat)
+ [ft_strncat](https://github.com/gcamerli/libft/wiki/Part-1#ft_strncat)
+ [ft_strlcat](https://github.com/gcamerli/libft/wiki/Part-1#ft_strlcat)
+ [ft_strchr](https://github.com/gcamerli/libft/wiki/Part-1#ft_strchr)
+ [ft_strrchr](https://github.com/gcamerli/libft/wiki/Part-1#ft_strrchr)
+ [ft_strstr](https://github.com/gcamerli/libft/wiki/Part-1#ft_strstr)
+ [ft_strnstr](https://github.com/gcamerli/libft/wiki/Part-1#ft_strnstr)
+ [ft_strcmp](https://github.com/gcamerli/libft/wiki/Part-1#ft_strcmp)
+ [ft_strncmp](https://github.com/gcamerli/libft/wiki/Part-1#ft_strncmp)
+ [ft_atoi](https://github.com/gcamerli/libft/wiki/Part-1#ft_atoi)
+ [ft_isalpha](https://github.com/gcamerli/libft/wiki/Part-1#ft_isalpha)
+ [ft_isdigit](https://github.com/gcamerli/libft/wiki/Part-1#ft_isdigit)
+ [ft_isalnum](https://github.com/gcamerli/libft/wiki/Part-1#ft_isalnum)
+ [ft_isascii](https://github.com/gcamerli/libft/wiki/Part-1#ft_isascii)
+ [ft_isprint](https://github.com/gcamerli/libft/wiki/Part-1#ft_isprint)
+ [ft_toupper](https://github.com/gcamerli/libft/wiki/Part-1#ft_toupper)
+ [ft_tolower](https://github.com/gcamerli/libft/wiki/Part-1#ft_tolower)

### **Description**

### **ft_memset**

| Name         | ft_memset |
|--------------|-----------|
| Prototype    | `void	*ft_memset(void *b, int c, size_t len)` |
| Description  | The memset() function fills the first n bytes of the memory area pointed to by s with the constant byte c. |
| Return value | The memset() function returns a pointer to the memory area b. |


### **ft_bzero**

| Name         | ft_bzero |
|--------------|----------|
| Prototype    | `void	ft_bzero(void *s, size_t n)` |
| Description  | The  bzero()  function  erases the data in the n bytes of the memory starting at the location pointed to by s, by writing zeroes (bytes containing '\0') to  that area. |
| Return value | None. |

### **ft_memcpy**

| Name         | ft_memcpy |
|--------------|-----------|
| Prototype    | `void	*ft_memcpy(void *dst, const void *src, size_t n)` |
| Description  | The  memcpy()  function copies n bytes from memory area src to memory area dest. The memory areas must not overlap.  Use memmove(3) if the memory areas do  overlap. |
| Return value | The memcpy() function returns a pointer to dst. |

### **ft_memccpy**

| Name         | ft_memccpy |
|--------------|------------|
| Prototype    | `void	*ft_memccpy(void *dst, const void *src, int c, size_t n)` |
| Description  |  The  memccpy() function copies no more than n bytes from memory area src to memory area dst, stopping when the character c is found. If the memory areas overlap, the results are undefined. |
| Return value | The memccpy() function returns a pointer to the next character in dst after  c, or NULL if c was not found in the first n characters of src. |

### **ft_memmove**

| Name         | ft_memmove |
|--------------|------------|
| Prototype    | `void	*ft_memmove(void *dst, const void *src, size_t len)` |
| Description  | The  memmove() function copies n bytes from memory area src to memory area dsst. The memory areas may overlap: copying takes place as though the bytes in src are first  copied  into a temporary array that does not overlap src or dst, and the bytes are then copied from the temporary array to dst. |
| Return value | The memmove() function returns a pointer to dst. |

### **ft_memchr**

| Name         | ft_memchr |
|--------------|-----------|
| Prototype    | `void	*ft_memchr(const void *s, int c, size_t n)` |
| Description  | The  memchr()  function  scans  the  initial n bytes of the memory area pointed to by s for the first instance of c.  Both c and the bytes of the memory area pointed to by s are interpreted as unsigned char. |
| Return value | The memchr() and memrchr() functions return a pointer to the matching byte or NULL if the character does not occur in the given memory area. |

### **ft_memcmp**

| Name         | ft_memcmp |
|--------------|-----------|
| Prototype    | `int	ft_memcmp(const void *s1, const void *s2, size_t n)` |
| Description  | The memcmp() function compares the first n bytes (each interpreted as unsigned char) of the memory areas s1 and s2. |
| Return value | The  memcmp()  function  returns  an integer less than, equal to, or greater than zero if the first n bytes of s1 is found, respectively, to be less than, to match, or be greater than the first n bytes of s2. For a nonzero return value, the sign is determined by the sign of the difference between the first pair of bytes (interpreted as unsigned char)  that  differ in s1 and s2. If n is zero, the return value is zero. |

### **ft_strlen**

| Name         | ft_strlen |
|--------------|-----------|
| Prototype    | `size_t  ft_strlen(const char *s)` |
| Description  | The strlen() function calculates the length of the string pointed to by s, excluding the terminating null byte ('\0'). |
| Return value | The strlen() function returns the number of characters in the string pointed to by s. |

### **ft_strdup**

| Name         | ft_strdup |
|--------------|-----------|
| Prototype    | `char	*ft_strdup(const char *s)` |
| Description  | The  strdup() function returns a pointer to a new string which is a duplicate of the string s.  Memory for the new string is obtained with malloc(3), and can be freed with free(3). |
| Return value | On  success, the strdup() function returns a pointer to the duplicated string.  It returns NULL if insufficient memory was available, with errno set to indicate the cause of the error.
 |

### **ft_strcpy**

| Name         | ft_strcpy |
|--------------|-----------|
| Prototype    | `char	*ft_strcpy(char *dst, const char *src)` |
| Description  | The strcpy() function copies the string pointed to by src, including the terminating null byte ('\0'), to the buffer pointed to by dst.  The strings may not overlap, and the destination string dst must be large enough to receive the copy.  Beware of buffer overruns! |
| Return value | The strcpy() and strncpy() functions return a pointer to the destination string dest. |

### **ft_strncpy**

| Name         | ft_strncpy |
|--------------|------------|
| Prototype    | `char *ft_strncpy(char * dst, const char * src, size_t len)` |
| Description  | The strncpy() function is similar, except that at most n bytes of src are copied.  Warning: If there is no null byte among the first  n  bytes  of  src,  the string placed in dst will not be null-terminated. If the length of src is less than n, strncpy() writes additional null bytes to dst to ensure that a total of n bytes are written. |
| Return value | The strcpy() and strncpy() functions return a pointer to the destination string dest. |

### **ft_strcat**

| Name         | ft_strcat |
|--------------|-----------|
| Prototype    | `size_t	ft_strlcat(char *dst, const char *src, size_t size)` |
| Description  |  The strcat() function appends the src string to the dst string, overwriting the terminating null byte ('\0') at the end of dst, and then adds a terminating null byte.  The strings may not overlap, and the dst string must have enough space for the result. If dst is not large enough, program behavior is  unpredictable; buffer overruns are a favorite avenue for attacking secure programs. |
| Return value | The strcat() and strncat() functions return a pointer to the resulting string dst. |

### **ft_strncat**

| Name         | ft_strncat |
|--------------|-----------|
| Prototype    | `char	*ft_strncat(char *s1, const char *s2, size_t n)` |
| Description  | The strncat() function is similar, except that it will use at most n bytes from src; and
src does not need to be null-terminated if it contains n or more bytes. As with strcat(), the resulting string in dst is always null-terminated. If  src  contains  n  or  more bytes, strncat() writes n+1 bytes to dst (n from src plus the terminating null byte).  Therefore, the size of dst must be at least strlen(dst)+n+1. |
| Return value | The strcat() and strncat() functions return a pointer to the resulting string dst. |

### **ft_strlcat**

| Name         | ft_strlcat |
|--------------|-----------|
| Prototype    | `size_t	ft_strlcat(char *dst, const char *src, size_t size)` |
| Description  |  The strlcat() function appends the NUL-terminated string src to the end of dst.  It will append at most size - strlen(dst) - 1 bytes, NUL-terminating the result. |
| Return value | The strlcpy() and strlcat() functions return the total length of the string they tried to create.  For strlcpy() that means the length of src.  For strlcat() that means the initial length of dst plus the length of src.  While this may seem somewhat confusing, it was done to make truncation detection simple. Note, however, that if strlcat() traverses size characters without finding a NUL, the length of the string is considered to be size and the destination string will not be NUL-terminated (since there was no space for the NUL).  This keeps strlcat() from running off the end of a string.  In practice this should not happen (as it means that either size is incorrect or that dst is not a proper “C” string).  The check exists to prevent potential security problems in incorrect code. |

### **ft_strchr**

| Name         | ft_strchr |
|--------------|-----------|
| Prototype    | `char	*ft_strchr(const char *s, int c)` |
| Description  | The strchr() function returns a pointer to the first occurrence of the character c in the string s. Here "character" means "byte"; these functions do not work with wide  or  multibyte characters. |
| Return value | The  strchr()  and strrchr() functions return a pointer to the matched character or NULL if the character is not found. The terminating null byte is  considered part  of the string, so that if c is specified as '\0', these functions return a pointer to the terminator. |

### **ft_strrchr**

| Name         | ft_strrchr |
|--------------|------------|
| Prototype    | `char *ft_strrchr(const char *s, int c)` |
| Description  | The strrchr() function returns a pointer to the last occurrence of the character c in the string s. Here "character" means "byte"; these functions do not work with wide  or  multibyte characters. |
| Return value | The  strchr()  and strrchr() functions return a pointer to the matched character or NULL if the character is not found. The terminating null byte is  considered part  of the string, so that if c is specified as '\0', these functions return a pointer to the terminator. |

### **ft_strstr**

| Name         | ft_strstr |
|--------------|-----------|
| Prototype    | `char	*ft_strstr(const char *haystack, const char *needle)` |
| Description  | The  strstr() function finds the first occurrence of the substring needle in the string haystack. The terminating null bytes ('\0') are not compared. |
| Return value | These  functions  return a pointer to the beginning of the located substring, or NULL if the substring is not found. |

### **ft_strnstr**

| Name         | ft_strnstr |
|--------------|------------|
| Prototype    | `char *ft_strnstr(const char *haystack, const char *needle, size_t len)` |
| Description  | The strnstr() function locates the first occurrence of the null-terminated string needle in the string haystack, where not more than len characters are searched. Characters that appear after a ‘\0’ character are not searched. |
| Return value | If needle is an empty string, haystack is returned; if needle occurs nowhere in haystack, NULL is returned; otherwise a pointer to the first character of the first occurrence of needle is returned. |

### **ft_strcmp**

| Name         | ft_strcmp |
|--------------|-----------|
| Prototype    | `int ft_strcmp(const char *s1, const char *s2)` |
| Description  | The strcmp() function compares the two strings s1 and s2.  It returns an integer less than, equal to, or greater than zero if s1 is found,  respectively,  to  be less than, to match, or be greater than s2. |
| Return value | The strcmp() and strncmp() functions return an integer less than, equal  to,  or greater  than  zero if s1 (or the first n bytes thereof) is found, respectively, to be less than, to match, or be greater than s2. |

### **ft_strncmp**

| Name         | ft_strncmp |
|--------------|------------|
| Prototype    | `int	ft_strncmp(const char *s1, const char *s2, size_t n)` |
| Description  | The strncmp() function is similar, except it compares only the first (at most) n bytes of s1 and s2. |
| Return value | The strcmp() and strncmp() functions return an integer less than, equal  to,  or greater  than  zero if s1 (or the first n bytes thereof) is found, respectively, to be less than, to match, or be greater than s2. |

### **ft_atoi**

| Name         | ft_atoi |
|--------------|---------|
| Prototype    | `int	ft_atoi(const char *str)` |
| Description  | The  atoi()  function  converts  the initial portion of the string pointed to by str to int. |
| Return value | The converted value. |

### **ft_isalpha**

| Name         | ft_isalpha |
|--------------|------------|
| Prototype    | `int	ft_isalpha(int c)` |
| Description  | Checks for an alphabetic character. |
| Return value | The  values returned are nonzero if the character c falls into the tested class, and zero if not. |

### **ft_isdigit**

| Name         | ft_isdigit |
|--------------|------------|
| Prototype    | `int	ft_isdigit(int c)` |
| Description  | Checks for a digit (0 through 9). |
| Return value | The  values returned are nonzero if the character c falls into the tested class, and zero if not. |

### **ft_isalnum**

| Name         | ft_isalnum |
|--------------|-----------|
| Prototype    | `int	ft_isalnum(int c)` |
| Description  | Checks  for an alphanumeric character. |
| Return value | The  values returned are nonzero if the character c falls into the tested class, and zero if not. |

### **ft_isascii**

| Name         | ft_isascii |
|--------------|-----------|
| Prototype    | `int	ft_isascii(int c)` |
| Description  | Checks  whether c is a 7-bit unsigned char value that fits into the ASCII character set. |
| Return value | The  values returned are nonzero if the character c falls into the tested class, and zero if not. |

### **ft_isprint**

| Name         | ft_isprint |
|--------------|-----------|
| Prototype    | `int	ft_isprint(int c)` |
| Description  | Checks for any printable character including space. |
| Return value | The  values returned are nonzero if the character c falls into the tested class, and zero if not. |

### **ft_toupper**

| Name         | ft_toupper |
|--------------|-----------|
| Prototype    | `int	ft_toupper(int c)` |
| Description  | If  c  is  a lowercase letter, toupper() returns its uppercase equivalent, if an uppercase representation exists in the current locale.  Otherwise, it returns c. If  c is neither an unsigned char value nor EOF, the behavior of these functions is undefined. |
| Return value | The value returned is that of the converted letter, or c if the  conversion  was not possible. |

### **ft_tolower**

| Name         | ft_tolower |
|--------------|-----------|
| Prototype    | `int	ft_tolower(int c)` |
| Description  | If c is an uppercase letter, tolower() returns its lowercase  equivalent,  if a lowercase representation exists in the current locale.  Otherwise, it returns c. If  c is neither an unsigned char value nor EOF, the behavior of these functions is undefined. |
| Return value | The value returned is that of the converted letter, or c if the  conversion  was not possible. |

### **Note**

For the assignment of this project it was forbidden to use the "restrict" qualifier from the **[c99](https://en.wikipedia.org/wiki/C99)** standard.
