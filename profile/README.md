<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/repath-sim/repath/main/brand/logo/repath-logo.svg">
    <img alt="repath" src="https://raw.githubusercontent.com/repath-sim/repath/main/brand/logo/repath-logo-day.svg" height="72">
  </picture>
</p>

<p align="center"><b>A free circuit simulator that runs in your browser.</b></p>

<p align="center">
  <a href="https://repath-lake.vercel.app">Open repath</a> ·
  <a href="https://github.com/repath-sim/repath">Source</a> ·
  <a href="https://github.com/repath-sim/repath/blob/main/CHANGELOG.md">Changelog</a>
</p>

Draw a circuit, press Run and watch it: a SPICE-class engine in Rust, compiled to WebAssembly, with a scope, a Bode plot, a DC sweep, and an Arduino Uno that runs real programs.

| Repository | What |
| --- | --- |
| [repath](https://github.com/repath-sim/repath) | The editor and the simulation engine |
| [avr-toolchain-wasm](https://github.com/repath-sim/avr-toolchain-wasm) | The AVR compiler as WebAssembly, so an Arduino sketch compiles in the page |
