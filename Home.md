# Argus - PC & Monitor Control Script

Argus is a python script for controlling monitor settings and PC commands over a local network using a YAML configuration file. It can change monitor inputs, control brightness and contrast, change orientation, sleep, shut down the computer, or start Plex.

## Features

* Monitor Control: Able to control monitor settings such as changing input source, brightness, contrast, and orientation.
* PC Control: The script can send commands to the computer to put it to sleep, shut it down, or start Plex.

## How to use Argus

Follow the below instructions to use Argus.

1. Make sure you have Python installed on your computer. You also need to install the `pyyaml` library, which can be installed using pip:
    ```bash
    pip install pyyaml
    ```
2. Modify `config.yaml` according to your requirements.
3. Run `argus.py`. and 'argustest.py' 
4. Output should appear like below:

![image](https://github.com/zerucodes/argus/assets/123906605/247f9499-2552-4c37-a1d1-6b4b4062ee5d)
5. Update config file, to enable command execution
### The Config File

The `config.yaml` file should contain the following:

```yaml
secret: "your secret here"
log_path: "path to your log file"
cmmExe: "path to your executable file"
enabled: False
```

## The `argus.py` Script

The `argus.py` script runs a loop that listens for incoming UDP packets. It then performs the desired action based on the content of the packet.

The data in the packets should be in the following format: `[_yoursecret_]._class _(target) command parameter`.

## Running the Script

When you run the `argus.py` script, it does the following:

* It loads the configuration from the `config.yaml` file.
* It logs some basic information about the script version, feature, log path, whether the user is an admin, and the current configuration.
* It sets up a UDP receiver socket and starts listening for incoming packets.
* When a packet is received, it parses the data and performs the corresponding command.
* If the command is not recognized or there's an error executing it, it logs a warning message.

## Troubleshooting

1. If you are not able to receive packets (especially when you try using multiple devices) check to make sure you are on a safe (private) network. This can be done in the windows Internet / Firewall settings. 
2. That's all the issues I've had, if you see anything fix it / report and congrats, you are now an open source developer. 