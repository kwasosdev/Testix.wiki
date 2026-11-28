# System Call ABI (`int 0x80`)

User programs invoke kernel services via software interrupt **`int 0x80`**.

## Calling Convention

- **`RAX`**: Syscall number (input) and return value (output).
- **`RDI`**: Argument 1
- **`RSI`**: Argument 2
- **`RDX`**: Argument 3
- **`R10`**: Argument 4

## Process Entry Point (`_start`)

When `loader::spawn_file(path, args)` launches a binary, the kernel places the null-terminated `args` string at the top of the user stack and passes its virtual pointer in **`RDI`**:

```cpp
extern "C" __attribute__((section(".text._start")))
void _start(const char* args);
```

## Syscall Table

| Number (`RAX`) | Name | Arguments (`RDI`, `RSI`, `RDX`) | Return (`RAX`) |
| :--- | :--- | :--- | :--- |
| `1` | `sys_putchar` | `char c` | `0` |
| `2` | `sys_yield` | — | `0` |
| `3` | `sys_exit` | — | Does not return |
| `4` | `sys_getchar` | — | ASCII char or `0` if empty |
| `5` | `sys_clear` | — | `0` |
| `6` | `sys_spawn` | `const char* path`, `const char* args` | `1` on success, `0` on failure |
| `7` | `sys_panic` | — | Triggers Kernel Panic |
| `8` | `sys_active_tasks` | — | Count of active Ring 3 tasks |
| `9` | `sys_readdir` | `size_t index`, `char* out_name`, `size_t* out_size` | `1` if entry exists, `0` at end |
| `10` | `sys_read_file` | `const char* name`, `void* buf`, `size_t max_size` | Bytes read or `-1` if not found |
| `11` | `sys_write_file` | `const char* name`, `const void* data`, `size_t size` | `1` on success, `0` on failure |
| `12` | `sys_remove_file` | `const char* name` | `1` on success, `0` if not found |
| `13` | `sys_set_color` | `uint32_t rgb` | `0` |
| `14` | `sys_chdir` | `const char* path` | `1` on success, `0` if invalid |
| `15` | `sys_getcwd` | `char* buf`, `size_t max_len` | `0` |
