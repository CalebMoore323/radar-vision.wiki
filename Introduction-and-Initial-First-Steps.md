# What is Radar?

**Radar** stands for **Ra**dio **D**etection **A**nd **R**anging. Radar uses radio waves to determine distances, directions, and velocities. [[[1]](https://www.noaa.gov/jetstream/doppler/how-radar-works)](https://www.noaa.gov/jetstream/doppler/how-radar-works)

For the scope of this project, we are interested in **monostatic radar**, which uses a single antenna for both transmitting and receiving. [[[2]](https://wx.erau.edu/faculty/mullerb/Wx365/Radar_components/radar_components.html)](https://wx.erau.edu/faculty/mullerb/Wx365/Radar_components/radar_components.html) Monostatic radar systems are simpler and less complex than **bistatic radar** configurations. Since this is an introduction to radar technology, simplicity is key. [[[3]](https://en.wikipedia.org/wiki/Bistatic_radar)](https://en.wikipedia.org/wiki/Bistatic_radar)

---

# Radar for Object Detection

## Potential Options

### Millimeter Wave Radar (mmWave) [[[4]](https://www.ti.com/lit/wp/spyy005a/spyy005a.pdf?ts=1745638138911)](https://www.ti.com/lit/wp/spyy005a/spyy005a.pdf?ts=1745638138911)

Millimeter wave (mmWave) radar emits electromagnetic waves with short wavelengths. Operating typically within the frequency range of **76–81 GHz** (approximately **4 mm wavelength**), mmWave radar can achieve millimeter-level accuracy. This makes it well-suited for person detection and generating point clouds. mmWave radar is frequently used in autonomous vehicles and represents a relatively recent advancement in radar technology. The novelty and ongoing developments in this area align well with our project's goal of developing a system from scratch.

> A practical example of an mmWave radar is the **TI AWR1642**, which is a **Frequency-Modulated Continuous-Wave (FMCW)** radar. Specifications can be found [[here](https://www.ti.com/tool/AWR1642BOOST)](https://www.ti.com/tool/AWR1642BOOST).

**Note from Daniel Lee:**  
_mmWave radar can utilize the Doppler effect for velocity measurement, thus functioning as Doppler radar. However, I am unsure if this is based in the driver or not._


