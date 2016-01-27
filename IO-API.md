This module handles operations onto files.

It is used to read from file and write to file. An important part is that it is able to write and read one bit at a time in a seamless way for other module.

# Reading

By default, the module reads from `./input.file`

At the begining, the following function must be called to initialize reading.

``` c
int create_reader()
```

> Return `1` on error, `0` otherwise.

---

After that, the following functions can be called to perfom reading operations

``` c
int read_byte()
```

> Return the next byte reader from file. The value can be a number in `[0, 256[` or `EOF`.

``` c
int read_bit()
```

> Return the next bit reader from file. The value can be a number in `[0, 1]` or `EOF`.

---

At the end, the following function must be called to terminate reading.

``` c
int delete_reader()
```

Return `1` on error, `0` otherwise.

---

Set filename of input file to open
``` c
void set_input(char*);
```

``` c
char* get_input();
```
> Return input filename


# Writing

By default, the module writes to `./output.file`

At the begining, the following function must be called to initialize writing.

``` c
int create_writer()
```

> Return `1` on error, `0` otherwise.

---

After that, the following functions can be called to perfom writing operations

``` c
int write_byte(int byte)
```

- `byte` a value in `[0,256[` to write

> Return `1` on error, `0` otherwise.

``` c
int write_bit(int bit)
```

- `bit` a value in `[0,1]` to write

> Return `1` on error, `0` otherwise.

---

At the end, the following function must be called to terminate writing.

``` c
int delete_writer()
```

> Return `1` on error, `0` otherwise.

---

Set filename of output file to open
``` c
void set_output(char*);
```

``` c
char* get_output();
```
> Return output filename
