https://gist.github.com/carlos8f/3473107

```
You can check whether this is a problem with netstat:

    # sysctl net.inet.tcp.msl
    net.inet.tcp.msl: 15000

    # sudo sysctl -w net.inet.tcp.msl=100
    net.inet.tcp.msl: 15000 -> 100
```