## Requirements

ampt-monitor currently requires Python 3. Support for Python 2.x is not
planned for the future.

Currently ampt-monitor only provides [Suricata IDS][suricata] EVE logging
support via the built-in `ampt-monitor-suricata-eve` plugin. Additional event
log plugins for other sensors are planned for future development. Event log
plugins may also be developed as external plugins.

### Environment

It is recommended to install ampt-monitor into a Python virtual environment
(virtualenv). In Python 3.6, the following example works (place the virtual
environment where desired, in this example we use `~/venv.d/ampt-monitor`):

    mkdir -p ~/venv.d
    python3 -mvenv ~/venv.d/ampt-monitor
    source ~/venv.d/ampt-monitor/bin/activate

The remainder of setup is completed within the virtual environment. To exit
the virtualenv, use the `deactivate` command.

The preferred installation method is to use Pip. ampt-monitor and
ampt-monitor-suricata-eve rely on a handful of libraries; all of them are
installed automatically.

## Setup

Install from a Git checkout:

    git clone https://github.com/nids-io/ampt-monitor.git
    cd ampt-monitor
    pip install core/
    pip install plugins/suricata_eve/

This installs `ampt-monitor` and the Suricata log module
`ampt-monitor-suricata-eve` into the virtualenv.

## Configuration

Prior to starting ampt-monitor, a configuration file must be installed. The
monitor will currently load the configuration file from the path
`/etc/ampt-monitor.conf`. The repository currently contains a sample
configuration file at `core/config/ampt-monitor.conf.sample`.

## Running AMPT Event Monitor

Execution of the AMPT monitor should be done as the superuser:

    # ampt-monitor

See the output of `ampt-monitor --help` for command line options that modify
the program configuration.


[suricata]: https://suricata-ids.org/  "Suricata free and open source, mature, fast and robust network threat detection engine"
[snort]: https://www.snort.org/  "Snort open source intrusion prevention system"
[ampt_manager]: https://github.com/nids-io/ampt-manager  "Management service for the AMPT passive network tools monitor"
[ampt_generator]: https://github.com/nids-io/ampt-generator  "Healthcheck packet generator for the AMPT passive network tools monitor"
[ampt_monitor]: https://github.com/nids-io/ampt-monitor  "Sensor alert monitor core package for the AMPT passive network tools monitor"

