**Note:** The setup I'm describing here is very similar to what I use at work. However, I myself have never used WSL for Scroom development. YMMV. (Please remove this note if you have gotten things to work)

**Note:** This describes using WSL2 without GUI support. [Gui support is coming][1] and you might want to give that a try.

# Installing WSL2

[Install WSL2][2] together with and Ubuntu distribution (20.04) Note that a relatively recent Windows 10 build is required (>=2004). I recommend following the “manual installation” procedure. Unless you want to become a Windows Insider 

By default WSL2 will try to consume all available resources (memory and cpu). You may want to enforce limits by following [these instructions][3]

# GUI support

Install [VcXsrv][4]. There's also `Xming` available, which does something similar, but it gave me errors with Qt applications, including my favorite `kdiff3`.

When starting `VcXsrv`, you have to answer a bunch of questions. You might want to save your answers into a `*.launch` file, and use that to start `VcXsrv` next time.

Mine currently reads:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<XLaunch WindowMode="MultiWindow" ClientMode="NoClient" LocalClient="False" Display="0" LocalProgram="xcalc" RemoteProgram="xterm" RemotePassword="" PrivateKey="" RemoteHost="" RemoteUser="" XDMCPHost="" XDMCPBroadcast="False" XDMCPIndirect="False" Clipboard="True" ClipboardPrimary="True" ExtraParams="" Wgl="True" DisableAC="True" XDMCPTerminate="False"/>
```

Now you have to tell Ubuntu how to locate your display. This is done by setting the `DISPLAY` environment variable. To avoid having to do that every time I start Ubuntu, I've added the following at the bottom of my `.bashrc`:

```bash
export WINDOWS_IP=$(awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null)
export DISPLAY=${WINDOWS_IP}:0
export LIBGL_ALWAYS_INDIRECT=1
```

Having done all that, you should be able to use WSL as you would a regular Ubuntu.


[1]: https://docs.microsoft.com/en-us/windows/wsl/tutorials/gui-apps#:~:text=You%20can%20now%20preview%20Windows%20Subsystem%20for%20Linux,Pin%20Linux%20apps%20to%20the%20Windows%20task%20bar
[2]: https://thermofisher-asg.atlassian.net/wiki/spaces/PHEN/pages/1957167326/System+development+environment+in+Windows+10+w+VSC+docker
[3]: https://docs.microsoft.com/en-us/windows/wsl/wsl-config#configure-global-options-with-wslconfig
[4]: https://sourceforge.net/projects/vcxsrv/