# Network Operations Documentation

This document provides an overview of the changes made to the `os_net.c` file in the Wazuh project, specifically focusing on the logging functionality added to network operations for better understanding and debugging.

## Introduction

The `os_net.c` file handles various network operations such as binding to ports, connecting to remote hosts, and sending/receiving data over TCP and UDP. To enhance the traceability and debugging of network issues, a logging mechanism has been introduced. This document explains the changes made and how to interpret the logs.

## Logging Function

A new logging function, `log_function`, has been added to record network operations. The function writes logs to `/var/ossec/logs/network_ops.log`.

### log_function Definition

```c
#include <stdio.h>
#include <time.h>
#include <stdarg.h>

#define LOG_FILE "/var/ossec/logs/network_ops.log"

void log_function(const char *function_name, const char *format, ...) {
    time_t now = time(NULL);
    char timestamp[26];
    strftime(timestamp, sizeof(timestamp), "%Y-%m-%d %H:%M:%S", localtime(&now));
    
    FILE *log_file = fopen(LOG_FILE, "a");
    if (log_file) {
        fprintf(log_file, "message run | %s | %s", timestamp, function_name);
        
        if (format) {
            va_list args;
            va_start(args, format);
            fprintf(log_file, " | ");
            vfprintf(log_file, format, args);
            va_end(args);
        }
        
        fprintf(log_file, "\n");
        fclose(log_file);
    }
}
```

### Parameters

- `function_name`: The name of the function being logged.
- `format`: A format string (similar to `printf`) for additional details.
- `...`: Variable arguments corresponding to the format string.

## Instrumented Functions

The following functions have been instrumented with logging calls:

1. **OS_Bindport**: Logs the port, protocol, IP address, and IPv6 flag when binding a port.
2. **OS_Connect**: Logs the connection details including port, protocol, IP address, and IPv6 flag.
3. **OS_Bindporttcp**: Logs details specific to binding a TCP port.
4. **OS_Bindportudp**: Logs details specific to binding a UDP port.
5. **OS_BindUnixDomainWithPerms**: Logs details for binding a Unix domain socket with permissions.
6. **OS_BindUnixDomain**: Logs details for binding a Unix domain socket.
7. **OS_ConnectUnixDomain**: Logs details for connecting to a Unix domain socket.
8. **OS_SendTCP**: Logs details when sending a TCP packet.
9. **OS_SendTCPbySize**: Logs details when sending a TCP packet of a specific size.
10. **OS_SendUDPbySize**: Logs details when sending a UDP packet of a specific size.
11. **OS_AcceptTCP**: Logs details when accepting a TCP connection.
12. **OS_RecvTCP**: Logs details when receiving a TCP packet.
13. **OS_RecvTCPBuffer**: Logs details when receiving a TCP packet into a buffer.
14. **OS_RecvUDP**: Logs details when receiving a UDP packet.
15. **OS_RecvConnUDP**: Logs details when receiving a message from a connected UDP socket.
16. **OS_RecvUnix**: Logs details when receiving a message from a Unix socket.
17. **OS_SendUnix**: Logs details when sending a message using a Unix socket.
18. **OS_GetHost**: Logs details when retrieving the IP of a host.
19. **OS_CloseSocket**: Logs details when closing a socket.
20. **OS_SetKeepalive**: Logs details when setting the keepalive option on a socket.
21. **OS_SetKeepalive_Options**: Logs details when setting keepalive parameters on a socket.

## Example Log Entries

Here are some example log entries to illustrate the format and content:

```
2024-07-20 12:34:56 | OS_Bindport | port: 8080, proto: 6, ip: 192.168.1.1, ipv6: 0
2024-07-20 12:35:01 | OS_Connect | port: 8080, proto: 6, ip: 192.168.1.2, ipv6: 0
2024-07-20 12:35:05 | OS_SendTCP | socket: 3, msg length: 128
2024-07-20 12:35:10 | OS_RecvTCP | socket: 3, received length: 256
2024-07-20 12:35:15 | OS_CloseSocket | socket: 3
```

## Conclusion

The addition of logging to the `os_net.c` file enhances the traceability and debugging of network operations within the Wazuh environment. By examining the logs, administrators and developers can gain insights into network activities and identify potential issues more effectively.

If you encounter any issues or need further assistance, please consult the Wazuh documentation or reach out to the support team.