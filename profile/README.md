# IPMIDeck

IPMIDeck is a self-hosted web dashboard for servers with a BMC (iDRAC, iLO, IMM, XCC). It reads the sensors, sets the fan speed and turns servers on and off over IPMI, from one page in your browser.

[![The IPMIDeck dashboard: a PowerEdge R720 seen from above with its fan speeds and temperatures, its fans and a temperature chart](https://raw.githubusercontent.com/ipmideck/.github/main/profile/dashboard.webp)](https://github.com/ipmideck/IPMIDeck)

Draw a fan curve, pick the temperature it follows, and the fans keep to it even with the browser closed. Above the safety temperature they go to 100%. The event log and the serial and part numbers of the hardware are there too.

Fan control is tested on Dell PowerEdge and experimental on Supermicro (X10 and later) and IBM System x. HPE, Lenovo and other IPMI 2.0 servers get everything except fan control.

## Install

With Docker on Linux:

```bash
docker run -d --name ipmideck --network host -v ipmideck-data:/data devluigi06/ipmideck:latest
```

With pip, on a machine that has Python 3.11 or later and `ipmitool`:

```bash
pip install ipmideck
ipmideck start
```

Then open `http://<your-ip>:3000`. Docker Desktop on Windows and macOS needs `-p 3000:3000` in place of `--network host`.

## Links

- [Website](https://ipmideck.com) and [documentation](https://docs.ipmideck.com/en/getting-started)
- [Source code](https://github.com/ipmideck/IPMIDeck), Apache 2.0
- [Docker Hub](https://hub.docker.com/r/devluigi06/ipmideck) and [PyPI](https://pypi.org/project/ipmideck/)
- Questions and ideas go in [Discussions](https://github.com/ipmideck/IPMIDeck/discussions), bugs in [Issues](https://github.com/ipmideck/IPMIDeck/issues)
