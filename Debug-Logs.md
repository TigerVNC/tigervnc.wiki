In many cases it is difficult to tell what is going on with the system without looking at log files. It is also often necessary to increase the amount of logging to figure things out. This page lists how to get those log files on different platforms.

# Linux / Unix

## Client

Simply add `-Log *:stderr:100` to the `vncviewer` command line and it will output more logging. You can then easily pipe this to a file in order to attach to a bug report:

    $ vncviewer -Log *:stderr:100 > tigervnc-viewer.log

You can also specify `-Log *:file:100` and you'll get a log as `/tmp/vncviewer.log` instead.

Note that when you use the `-Log` command line option, vncviewer will display a semi-transparent debug graph in the lower right corner of the client window.  This graph shows connection throughput information including input/output bit rate, pixel throughput rate and so on.  This graph is painted atop the content of the client window and may obscure it.  You may disable this graph by omitting the `-Log` option.

Presently there does not seem to be a way to separately enable/disable logging and display of the connection throughput diagnosis graph.  [This issue provides more information.](https://github.com/TigerVNC/tigervnc/issues/1279)

## Server

There are multiple ways to start the server on Linux, and they will produce a log file in different places.

### vncserver

The log file is stored as `~/.local/state/tigervnc/<host>:<display>.log`¹. Extra logging can be enabled by adding the following parameter to `/etc/tigervnc/vncserver-config-defaults` or `~/.config/tigervnc/config`²:

```
Log=*:stderr:100
```

¹ `~/.vnc/<host>:<display>.log` if you have an older setup

² `~/.vnc/config` if you have an older setup.

### Xvnc

Logging is sent to stderr so a pipe is needed to store the output. E.g.:

    $ Xvnc -Log *:stderr:100 > tigervnc-Xvnc.log

### Xvnc via inetd

Unfortunately there is currently no way to get logging when started via inetd.

### x0vncserver

Logging is sent to stderr so a pipe is needed to store the output. E.g.:

    $ x0vncserver -Log *:stderr:100 > tigervnc-x0vncserver.log

### w0vncserver

Logging is sent to stderr so a pipe is needed to store the output. E.g.:

    $ w0vncserver -Log *:stderr:100 > tigervnc-w0vncserver.log

# Windows

## Client

Add the arguments `-Log *:file:100` and you'll get a log file as `vncviewer.log`. The client will try to put it in one of the directories `%TMP%`, `%TEMP%`, `%USERPROFILE%`, or `c:\temp`, in that order. Usually this means `C:\Users\<username>\AppData\Local\Temp`.

## Server

For user mode, add the arguments `-Log *:file:100` and you'll get a log file as `C:\temp\WinVNC4.log`. Note that you have to create `c:\temp` before you start the server.

In service mode, you instead need to set the `Log` value in `HKEY_LOCAL_MACHINE\Software\TigerVNC\WinVNC4` in the registry.

You can also set the logging to `*:EventLog:100` and you'll get the log messages in Windows normal Event Viewer.

# OS X

The easiest way is to redirect logging to the file `/tmp/vncviewer.log` using:

```console
$ open -a TigerVNC --args -Log *:file:100
```

If TigerVNC is not installed in Applications then you need to specify the path to the app bundle:

```console
$ open /some/path/TigerVNC --args -Log *:file:100
```