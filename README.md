# DOD SR460H refit
 I got this old (1999) piece of equipment for cheap, second hand. Basic distribution amp, stereo in, 6 channels out. What was worst for me was the hiss. Every channel had unusable amount of high frequency hiss/noise that made this amp unusable for me.
## Scope of this refit
I wanted to get rid of noise and have independent channels. I want to reuse original chassis and power transformer, most of front panel connectors and volume potentiometers. Goal is to have 4 small, separate headphone amp boards and respective input boards (made by PCB manufacturer as one panel with breakaway tabs) and separate power supply board (made by me).
 ## The internals
 This amp has fairly intricate internals, left side contains input buffers and (very strange) [JRC13600D](docs/NJM13600_NJM13700.pdf) transconductance amplifier, which is probably responsible for soft-start and maybe clipping control? Some JRC4560 audio op-amps do the processing and also one (why just this one?) JRC2904 op-amps, which is just basically worse version of the 4560.
 
 ![PCB from original amp](docs/gutshot.jpg)

 Visible on right side, I already experimented with replacing original TDA2822 power amp chips, which I've found to be main source of noise, with some adapter boards I designed. Those contained audio op-amps, and turned respective channels to basic CMoy amps. Also the enormous capacitor I soldered in trying to fight noise and hum.
 
 Whole device is powered from small 24-0-24 ACV transformer, but no split-rail supply is used. Instead, there are 3 (yes, three!) 7812 regulators providing three 12 V single supply rails. Transformer is connected via 2,54mm connector. 
## Known parts and dimensions

 - Input/output connectors - knockoff Neutrik NRJ6HH.
 - Power input connector - 3pin Molex KK254 or similar.
 - Volume potentiometrs - same footprint as Alps RK163 type, dual, C50K (weird choice).
 - Center-center distance between volume pot and output connector = 26,5mm. This has to be replicated to fit existing chassis holes.
 - 6,35mm jack protrusion from PCB ~ 2mm. No nuts are used in original design.
 - 1u/50V and 10u/16V THT capacitors with 5mm pin spacing, useful to reuse as input coupling.
 - 3x 7812 regulators in TO-220 packages. One can be reused for positive rail regulator and maybe some auxiliary rail for future use (like level indicator, or output delay/protection).

Since the plan is to make new amp boards mostly SMD, I'm not worried about physical space.
