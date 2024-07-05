## `get-local` Command

The `get-local` command is a feature within the IP-Reveal Headless application designed to retrieve and display the system's local IP address. This command is crucial for users who need to identify the local IP address of the device running the IP-Reveal Headless script, whether for network configuration, local server setup, or troubleshooting purposes.

### Usage

#### Basic Usage

To execute the `get-local` command, run the IP-Reveal Headless script with the command as an argument:

```sh
ip-reveal-headless get-local
```

#### Subshell Usage

Using the `get-local` command in a subshell:

```sh
streamlit run app.py --ip $(ip-reveal-headless get-local)
```

Or with the alias:

```sh
streamlit run app.py --ip $(ip-reveal local)
```

### Description

When the `get-local` command is executed, IP-Reveal Headless initiates a network socket to determine the local IP address of the system on which it is running. The local IP address is then printed to the console, providing the user with immediate access to this important piece of network information.

### Output

The command outputs the system's local IP address as a string. This output can be directly utilized in network configurations, local server setups, or for troubleshooting network issues.

### Example

To retrieve and display the local IP address of your system, you would use the following command:

```sh
ip-reveal-headless get-local
```

Upon execution, the script will print the local IP address of the system to the console.

### Note

The `get-local` command is part of the comprehensive suite of tools provided by IP-Reveal Headless aimed at facilitating network diagnostics and information retrieval. It uses Python's standard socket library to ensure compatibility and reliability across various operating systems and environments.

----
<p align="center"> <img src="https://github.com/Inspyre-Softworks/ip-reveal-headless/assets/43686206/5ed0e100-34ab-4b75-827c-f6943ee08fb2)" /> </p>
