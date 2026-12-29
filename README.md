# Sensor Payload and Data Logger (Raspberry Pi Pico W)

A battery-powered data logger that records motion and environmental data to a microSD card, with no laptop attached.

![The first build: a Pico W on a breadboard wired to the BME280](docs/progress_photos/pico_bme280_top_down.jpg)

**Who did what:** I did the wiring, soldering, integration and testing. AI wrote the code, and I worked through it until I understood it, then put it in place and tested it.

## What it does

| Part | Job | Connection |
|---|---|---|
| Raspberry Pi Pico W | Runs the logger in MicroPython | |
| SparkFun BMI270 | 6-axis motion: acceleration and rotation | I2C |
| SparkFun BME280 | Temperature, pressure and humidity | I2C, address `0x77` |
| SSD1306 OLED, 128 × 64 | Session number, sample count, live roll graph and tilt indicator | I2C, address `0x3d` |
| microSD breakout | One CSV file per power-up | SPI |

[`firmware/main.py`](firmware/main.py) takes about one sample a second and logs 12 columns: time, temperature, pressure, humidity, acceleration (x, y, z), rotation (x, y, z), roll and pitch. A counter on the card gives every power-up its own file, so runs never mix.

## Test results

| Test | Result | Data |
|---|---|---|
| Three-position tilt test (BMI270) | Total acceleration within 2% of gravity in each position | [Readings](docs/imu_tilt_test.md) |
| 60 s in a still room (BME280) | Temperature 23.36 °C, standard deviation 0.015 °C | [Summary](data/processed/bme280_summary_stats.txt) |
| 5 min in a still room (BME280) | Temperature fell 0.39 °C, humidity rose 0.66 points | [Summary](data/processed/bme280_5min_summary_stats.txt) |
| Hand near the sensor, second trial (BME280) | Humidity rose from 54.4% to 58.4%, then returned to 54.8% | [Summary](data/processed/bme280_thermal_response_trial2_summary.txt) |

![Humidity during the second hand-near trial](data/processed/bme280_thermal_response_trial2_humidity.png)

The first hand-near trial never settled back to its starting point, so I repeated it under the same three-part plan: baseline, hand near, recovery. The second trial captured 285 of about 300 expected samples, so some serial rows were dropped.

## What went wrong

The BME280 failed partway through. I swapped I2C controllers, ran component and board checks, and ruled out the wiring and the breadboard before concluding that the sensor itself was dead.

## Limits

- One sample a second is fine for room conditions, but far too slow for a rocket or a kart.
- The motion sensor starts in its 2 g range, which a launch would exceed.
- There's no clock on board, so files record time since power-up, not the date.

## Next

- Log at 100 samples a second in a higher range, and start recording at launch
- Fly it in my Level 1 rocket
- Move from the breadboard to a soldered board with an enclosure

## Repository

```
firmware/    MicroPython for the Pico W; main.py is the logger
analysis/    Python scripts for plots and summary statistics
data/        Raw CSV logs and processed plots
docs/        Wiring notes, test procedures and photos
bom/         Parts list
tools/       Serial capture script for the laptop
```

## Author

**Shourya Patel**, Physics (Mechanical Engineering minor), Stony Brook University
[Portfolio](https://xerette.github.io) · [LinkedIn](https://www.linkedin.com/in/shourya-patel05/)
