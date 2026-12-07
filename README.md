<div align="center">

<h1>soc-mcu</h1>

<a href="https://github.com/Tape-Out/xrspec"><img alt="spec" src="https://img.shields.io/badge/spec-v0.3-2E3440?style=flat-square"></a>
<img alt="lang" src="https://img.shields.io/badge/lang-BSV-4C6A92?style=flat-square">
<img alt="bus" src="https://img.shields.io/badge/bus-apb4-5E81AC?style=flat-square">
<a href="LICENSE-MIT"><img alt="MIT" src="https://img.shields.io/badge/MIT-5E81AC?style=flat-square"></a>
<a href="LICENSE-APACHE"><img alt="Apache-2.0" src="https://img.shields.io/badge/Apache--2.0-6D8CB5?style=flat-square"></a>
<a href="LICENSE-MULAN"><img alt="MulanPSL-2.0" src="https://img.shields.io/badge/MulanPSL--2.0-8FC6D6?style=flat-square"></a>

<sub>A microcontroller class SoC assembled entirely from the catalogue: a core, on chip memory, the timer, and eleven peripherals, with no RTL of its own.</sub>

</div>

<hr>

<h3>Architecture</h3>

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Instance</small></th><th align="center" valign="middle"><small>IP</small></th><th align="center" valign="middle"><small>Base Address</small></th></tr>
<tr><td align="center" valign="middle"><small><code>cpu</code></small></td><td align="center" valign="middle"><small><code>rvcore</code></small></td><td align="center" valign="middle"><small><code>-</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>mem</code></small></td><td align="center" valign="middle"><small><code>sram</code></small></td><td align="center" valign="middle"><small><code>0x80000000</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>clint</code></small></td><td align="center" valign="middle"><small><code>aclint</code></small></td><td align="center" valign="middle"><small><code>0x02000000</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>gpioa</code></small></td><td align="center" valign="middle"><small><code>gpio</code></small></td><td align="center" valign="middle"><small><code>0x10000000</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>gpiob</code></small></td><td align="center" valign="middle"><small><code>gpio</code></small></td><td align="center" valign="middle"><small><code>0x10000100</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>uart0</code></small></td><td align="center" valign="middle"><small><code>uart</code></small></td><td align="center" valign="middle"><small><code>0x10001000</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>uart1</code></small></td><td align="center" valign="middle"><small><code>uart</code></small></td><td align="center" valign="middle"><small><code>0x10001100</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>timer0</code></small></td><td align="center" valign="middle"><small><code>timer</code></small></td><td align="center" valign="middle"><small><code>0x10002000</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>pwm0</code></small></td><td align="center" valign="middle"><small><code>pwm</code></small></td><td align="center" valign="middle"><small><code>0x10003000</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>wdt0</code></small></td><td align="center" valign="middle"><small><code>wdt</code></small></td><td align="center" valign="middle"><small><code>0x10004000</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>spi0</code></small></td><td align="center" valign="middle"><small><code>spi</code></small></td><td align="center" valign="middle"><small><code>0x10005000</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>i2c0</code></small></td><td align="center" valign="middle"><small><code>i2c</code></small></td><td align="center" valign="middle"><small><code>0x10006000</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>rtc0</code></small></td><td align="center" valign="middle"><small><code>rtc</code></small></td><td align="center" valign="middle"><small><code>0x10007000</code></small></td></tr>
<tr><td align="center" valign="middle"><small><code>pinmux0</code></small></td><td align="center" valign="middle"><small><code>pinmux</code></small></td><td align="center" valign="middle"><small><code>0x1000B000</code></small></td></tr>
</table>
</div>

<hr>

<h3>Usage</h3>

```console
$ ran lint soc-mcu
$ ran test soc-mcu
$ ran build soc-mcu --no-synth
```

<hr>

<h3>License</h3>

Licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
