## `get-host` Command

The `get-host` command is a utility within the IP-Reveal Headless application designed to retrieve and display the system's apparent hostname. This command is essential for users who need to identify the hostname of the device running the IP-Reveal Headless script, whether for networking diagnostics, system identification, or logging purposes.

### Usage

To execute the `get-host` command, invoke the IP-Reveal Headless script with the command as an argument:

```sh
ip-reveal-headless get-host
```

### Description

When the `get-host` command is executed, IP-Reveal Headless performs a lookup to obtain the hostname of the system on which it is running. The hostname is then printed to the console, providing the user with immediate access to this critical piece of system information.

### Output

The command outputs the system's hostname as a string. This output can be used directly in scripts or manually noted for record-keeping and system management tasks.

### Example

To retrieve and display the hostname of your system, you would use the following command:

```sh
ip-reveal-headless get-host
```

Upon execution, the script will print the hostname of the system to the console.

### Note

The `get-host` command is part of the broader suite of tools provided by IP-Reveal Headless aimed at simplifying network diagnostics and information retrieval. It leverages Python's standard networking libraries to ensure compatibility and reliability across different operating systems and environments.