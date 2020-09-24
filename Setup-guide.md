# How to flash

There are a few possibilities to flash the Hpynos firmware

## Command

By default, pyocd is used to flash. 

The simple command is :
  `west flash`

To flash with jlink:
  `west flash --runer jlink`

To flash with nrfjprog:
  `west flash --runner nrfjprog`

