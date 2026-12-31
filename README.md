# Temperature Converter

A simple command-line Python script that converts temperatures between Celsius (°C) and Fahrenheit (°F).

## Features

- Convert Celsius to Fahrenheit
- Convert Fahrenheit to Celsius
- Supports decimal temperature values
- Handles invalid or non-numeric menu inputs safely without crashing

## How to Run

1. Make sure you have **Python 3** installed on your system.
2. Clone this repository or download `TemperatureConverter.py`.

```bash
git clone https://github.com/publicstaticvoidanurag/celsius-fahrenheit-converter.git
cd celsius-fahrenheit-converter
```

3. Run the script in your terminal:

```bash
python TemperatureConverter.py
```

## Example Usage

```text
Enter 1 for Celsius to Fahrenheit conversion or 2 for Fahrenheit to Celsius conversion: 1
Enter temperature in Celsius: 25
25.0°C is equal to 77.0°F
```

## Notes

- The script performs one conversion per run and exits automatically afterward.
- Temperature values must be valid numbers.

## Future Improvements

- [ ] Add a loop so users can perform multiple conversions without restarting the script.
- [ ] Add error handling (`try/except`) for non-numeric temperature inputs.

## Author

Anurag Kumar

GitHub: [@publicstaticvoidanurag](https://github.com/publicstaticvoidanurag)
