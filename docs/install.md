# Installation

This section focuses on how to install on a Raspberry Pi with Debian Bookworm 12.

## Using `git` and `make`

The [Raspberry Pi OS](https://www.raspberrypi.com/software/operating-systems/) does not allow to install Python software using `pip`.
Trying to install a Python package that way leads to an error like:

```sh
error: externally-managed-environment [...]
```

That means that to install Python software, a virtual environment has to be used.
This procedure automates the creation of the venv and has been tested on Raspberry Pi OS 12 (bookworm). 
Just copy-paste on your raspberry each command:

```sh
sudo su
# python3-dev is needed by a dependency (rpi-gpio) which compiles native C code
# pigpiod is a package providing the daemon that is required by the pigpio GPIO factory
apt install git python3-venv python3-dev pigpiod
cd /root
git clone https://github.com/f18m/rpi2home-assistant.git
cd rpi2home-assistant/
make raspbian_install
make raspbian_enable_at_boot
make raspbian_start
```

Then of course it's important to populate the configuration file, with the specific pinouts for your raspberry HATs
(see [Preqrequisites](#prerequisites) section). 

## Using Pypi and `pip`

This project is packaged as a Python wheel at https://pypi.org/project/rpi2home-assistant/.
This makes it possible to install rpi2home-assistant using `pip`.
The procedure relies also in this case on the creation of a venv:

```sh
apt install python3-venv
python3 -m venv rpi2home-assistant-venv
source rpi2home-assistant-venv/bin/activate
pip3 install rpi2home-assistant
```

## Deploy/test with Docker

This project also provides a multi-arch docker image to ease testing.
You can launch this software into a docker container by running:

```sh
docker run -d \
   --volume <your config file>:/etc/rpi2home-assistant.yaml \
   --privileged --hostname $(hostname) \
   ghcr.io/f18m/rpi2home-assistant:<latest version>
```

For an MQTT broker that requires authentication, set `MQTT_BROKER_PASSWORD` to supply
the password through an environment variable. To avoid exposing the password in the
container environment, mount a secret file and set `MQTT_BROKER_PASSWORD_FILE` to its
path, for example:

```sh
docker run -d \
   --volume <your config file>:/etc/rpi2home-assistant.yaml:ro \
   --volume <path to secret file>:/run/secrets/mqtt_password:ro \
   --env MQTT_BROKER_PASSWORD_FILE=/run/secrets/mqtt_password \
   --privileged --hostname $(hostname) \
   ghcr.io/f18m/rpi2home-assistant:<latest version>
```

Provide the broker username in the configuration file's `mqtt_broker.user` setting.
If both password environment variables are set, `MQTT_BROKER_PASSWORD` takes
precedence over `MQTT_BROKER_PASSWORD_FILE`. A password set in either environment
variable overrides the YAML `mqtt_broker.password` value. A trailing newline in a
password file is ignored.

### Docker Compose

A ready-to-use example is available in [docker-compose.example.yml](docker-compose.example.yml).
Copy it to your Raspberry as `docker-compose.yml`, put your configuration file next to it as
`rpi2home-assistant.yaml` and launch it with `docker compose up -d`.
Note that the `pigpiod` daemon must be running on the host (`apt install pigpiod`), because the
container uses host networking to reach it.

However please note that using Docker on a Raspberry PI is probably an overkill for this application,
so the preferred way to save CPU is to install using a dedicated Python venv (see above).
