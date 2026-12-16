# Wave Physics Labs

![Wave Physics Labs](physique-des-ondes.webp)

Interactive summary of three wave physics labs I did at SeaTech (Université de Toulon, 2025). The page explains each experiment and lets you play with the key parameters in the browser.

**Live page:** https://julien-dubuc.github.io/wave-physics-labs/

## Labs

### 1. Wave reflection on a sloping beach
Wave flume tests on an inclined plane. The incident and reflected waves add up to an envelope whose maxima and minima give the incident amplitude and the reflection coefficient:

```
a_i = (A_max + A_min) / 2
R   = (A_max - A_min) / (A_max + A_min)
```

Four tests with two slopes (17.5° and 25°) and two wave periods (0.7 s and 1.5 s). The short-period waves broke on the slope. The long-period waves gave clean partial reflection (R ≈ 0.21 and 0.24).

### 2. Tidal signal analysis
One year of sea-level data from an Ifremer station (HTM-NET network), analysed with an FFT in MATLAB. The spectrum shows the diurnal (K1, O1), semi-diurnal (M2, S2, K2) and quarter-diurnal (M4, MS4, MN4) components. With one year of data, the frequency resolution is fine enough to separate S2 and K2. The signal is then rebuilt from 7 harmonics and compared with the measurements.

### 3. Energy flux of plane and cylindrical waves
Wave basin tests at 2.5 Hz through a breakwater with a central gap. Upstream, the plane wave keeps a constant energy flux. Downstream, the wave spreads out from the gap and the flux drops roughly as 1/r, measured with level probes at 0.50 m, 1.00 m and 1.35 m.

## Interactive figures

- Reflection coefficient slider showing the envelope, nodes and the λ/2 spacing
- Tide reconstruction where each harmonic can be switched on or off
- Top view of the basin with the probe layout, plus the measured energy flux against distance

## Files

```
index.html               single-file page (HTML, CSS, vanilla JS, canvas)
physique-des-ondes.webp  cover image
```

No build step and no dependencies. Open `index.html` in a browser. Fonts load from jsDelivr.

## Author

Julien Dubuc, SYSMER engineering student at SeaTech, Université de Toulon
