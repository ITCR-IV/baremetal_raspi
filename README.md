# Baremetal Nucleo

Dos programas bare-metal en Rust: uno para una Raspberry Pi 3 y otro para una
tarjeta Nucleo-H745ZI-Q.

> **Estado actual:** nunca realicé la conexión entre tarjetas. La idea
> original era que la Nucleo enviara la temperatura a la Raspberry por UART,
> pero esa comunicación no está implementada: la Nucleo no transmite nada
> y la Raspberry solo hace eco de lo que recibe.

## Crates

En este proyecto hay 3 "paquetes" o "crates" como se llaman en Rust:

- [`nucleo-sensors`](./nucleo-sensors): Lee la temperatura de un ISM330DHCX y la muestra en un display de 7 segmentos.
- [`baremetal-raspi`](./baremetal-raspi): Paquete para ejecutar en Raspberry 3 de manera bare-metal. (De momento solo es un echo por UART con LEDs de actividad.)
- [`common-types`](./common-types): Biblioteca que contiene tipos que se comunican a través de UART entre el microcontrolador y la Raspbery.

En cada directorio hay un `README.md` con más información.
