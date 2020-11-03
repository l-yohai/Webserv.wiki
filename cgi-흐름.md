execve(args, argv, envp)

---

1. args

  -> cgi path

2. argv

  -> config file?

---

pipe & fork

```C
result_cgi_fd = open() // cgi 결과를 저장할 파일, O_CREAT

// pid == 0

close(pipe[1])
dup2(result_cgi_fd, 1)
(stat 등으로 검사)
dup2(pipe[0], 0)
execve

// pid == 1
write(pipe[1], response_body, len)
close(pipe[1])
waitpid(pid, 0, 0)
close(result_cgi_fd)
close(pipe[0])

---

tmp_fd = open(cgi_result_file)
read(tmp_fd)

// read 성공 시 close(tmp_fd)

result parsing -> startLine + Headers + Body
```