## Requirements

ampt-monitor currently requires Python 2 and has been tested on Python
2.6 and 2.7 Support for Python 3 is planned for the future.

Currently ampt-monitor only provides [Suricata IDS][suricata] EVE logging
support via the `ampt-monitor-suricata` module. Additional event log modules
are planned for future development.

### Environment

It is recommended to install ampt-monitor into a Python virtual environment
(virtualenv). In Python 2.7, the following example works (place the virtual
environment where desired, in this example we use `~/venv.d/ampt-monitor`):

    mkdir -p ~/venv.d
    virtualenv ~/venv.d/ampt-monitor
    source ~/venv.d/ampt-monitor/bin/activate

The remainder of setup is completed within the virtual environment. To exit
the virtualenv, use the `deactivate` command.

The preferred installation method is to use Pip. ampt-monitor and
ampt-monitor-suricata rely on a handful of libraries; all of them are
installed automatically.

## Setup

Install from a Git checkout:

    git clone https://github.com/nids-io/ampt-monitor.git
    cd ampt-monitor/core
    pip install .
    cd ../suricata
    pip install .

This installs `ampt-monitor` and the Suricata log module
`ampt-monitor-suricata` into the virtualenv.

## Configuration

Prior to starting ampt-monitor, a configuration file must be installed. The
monitor will currently load the configuration file from the path
`/etc/ampt-monitor.conf`. The software repository currently contains a sample
configuration file that can be modified as needed at
`core/config/ampt-monitor.conf.sample`. Here is an example:

```
# /etc/ampt-monitor.conf
[global]
utc_offset = 0
monitor_id = 1
logfile = /var/log/ampt-monitor.log
url = https://ampt.example.com:8443/log/receivedlog/

[mon1]
utc_offset = 0
type = suri
sid = 3900001
path = /var/log/suricata/eve.json
```

## Running AMPT Event Monitor

Execution of the AMPT monitor should be done as the superuser:

    # ampt-monitor


[suricata]: https://suricata-ids.org/  "Suricata free and open source, mature, fast and robust network threat detection engine"
[snort]: https://www.snort.org/  "Snort open source intrusion prevention system"
[ampt_manager]: https://github.com/nids-io/ampt-manager  "Management service for the AMPT passive network tools monitor"
[ampt_generator]: https://github.com/nids-io/ampt-generator  "Healthcheck packet generator for the AMPT passive network tools monitor"
[ampt_monitor]: https://github.com/nids-io/ampt-monitor  "Sensor alert monitor core package for the AMPT passive network tools monitor"

