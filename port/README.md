# Ports 

### Brief 

Here are where the device ports live, along with their generic intefaces. No doubt these interfaces will be expanded over time with all manner of helper and one-off implementations for specific things. Ahem. I mean, strictly clean code. 

### Port libraries 

- port_types: required by most of the other code, contains basic return types, error codes, integer definitions and word sizes, etc. 
- port_rtos: defines the ported rtos functions; currently just a basic subset for freertos, but will expand later
- port_log: logging for different devices and interfaces. 
- port_interface
  - i2c: a generic i2c interface 
  - spi: a generic spi interface
  - uart: a generic uart interface 
- port_driver 
  - gpio: a generic gpio interface 

### Notation and Function Naming

Functions are structured as follows

__return_value__ = __item_action_what_when__(__object__, __in__, __out__)

Where in is generally a value or pointer and return is 
a pointer. Generally speaking. Of course not all functions require all identifiers or fields.

### Folder Structure 

```

port/
├── driver/
    ├── include/  # Public port header file
    └── {port_name}/ # device port folder
        ├── {port_source.c} # port source code
        └── include/ # private port headers
    └── {another_port_name} 
        ... 
└── CMakeLists.txt # Adds build arguments to determine which port is built) 

```

This is the approximate structure found throughout the port system. 
```


```
