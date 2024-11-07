For programming the WS2812B LEDs, the following libraries are used:
- [FastLED](https://github.com/FastLED/FastLED)

# 11/5/2024 (Truong)

## LED Array Programming
- In total, 6 separate LED arrays need to be controlled by the ESP32
- 4 of these arrays are used to display the numbers on the digital clock.
- 1 of these arrays are used to display current mode when clicking the mode button
- 1 of these arrays are used for the lamp lighting

## Custom Library
- Using FastLED with a custom library as a wrapper will help with reducing the amount of code needed for a specific action.
- Action 1: Write a number to a 7-segment display
- Action 2: Select mode of clock on 2-segment display
- Action 3: Single-color lighting for lamp section
- (Opt) Action 4: Wait animations for WIFI connecting


