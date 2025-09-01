\# 🔄 Unit Converter



A simple Python program that converts between different units of measurement.  

Supports \*\*temperature\*\*, \*\*length\*\*, and \*\*weight\*\* conversions.  

Runs in a loop until the user decides to stop.



---



\## 📌 Features



\### 🌡 Temperature

\- Celsius ↔ Kelvin ↔ Fahrenheit



\### 📏 Length

\- Meter ↔ Kilometer ↔ Centimeter ↔ Millimeter ↔ Mile ↔ Yard ↔ Foot ↔ Inch



\### ⚖ Weight

\- Kilogram ↔ Gram ↔ Milligram ↔ Metric ton ↔ Pound ↔ Ounce ↔ Carat



---



\## 💬 Example usage



What is the area of the conversion? (enter: temp, length, weight) length

What type of unit you want to convert? meter

What type of unit you want to convert to? mile

What is the value you want to convert? 1000

0.621371

Do you want to continue? yes/no no



---



\## 🛠 Technologies used

\- Python 3.x

\- Simple input/output loop

\- Input normalization (`.strip().lower()`)



---



\## 🇵🇱 Opis po polsku



Program w Pythonie do konwersji jednostek.  

Obsługuje \*\*temperaturę\*\*, \*\*długość\*\* i \*\*masę\*\*.  

Działa w pętli, aż użytkownik wpisze „no”.



\### Obsługiwane konwersje

\- 🌡 Temperatura: °C ↔ K ↔ °F  

\- 📏 Długość: m ↔ km ↔ cm ↔ mm ↔ mile ↔ jardy ↔ stopy ↔ cale  

\- ⚖ Waga: kg ↔ g ↔ mg ↔ t ↔ funty ↔ uncje ↔ karaty  



---



\## 🚀 How to run



1\. Clone the repo:

&nbsp;  ```bash

&nbsp;  git clone https://github.com/moroniq/unit\_converter.git

Run the script:

python unit\_converter.py



\## 📊 Conversion reference tables



Below are sample conversion tables to verify correctness of the program.  

They show how values are converted between different units supported by the converter.



---



\### 📏 Length



| From ↓ / To → | Kilometer | Meter  | Centimeter | Millimeter | Mile     | Yard    | Foot    | Inch    |

|---------------|-----------|--------|------------|------------|----------|---------|---------|---------|

| \*\*1 Kilometer\*\* | 1         | 1000   | 100,000    | 1,000,000  | 0.621371 | 1093.61 | 3280.84 | 39370.1 |

| \*\*1 Meter\*\*     | 0.001     | 1      | 100        | 1000       | 0.000621 | 1.09361 | 3.28084 | 39.3701 |

| \*\*1 Mile\*\*      | 1.60934   | 1609.34| 160,934    | 1,609,340  | 1        | 1760    | 5280    | 63360   |



---



\### ⚖ Weight



| From ↓ / To → | Kilogram | Gram  | Milligram   | Metric ton | Pound  | Ounce  | Carat  |

|---------------|----------|-------|-------------|------------|--------|--------|--------|

| \*\*1 Kilogram\*\*  | 1        | 1000  | 1,000,000   | 0.001      | 2.2046 | 35.274 | 5000   |

| \*\*1 Gram\*\*      | 0.001    | 1     | 1000        | 0.000001   | 0.0022 | 0.0353 | 5      |

| \*\*1 Pound\*\*     | 0.4536   | 453.6 | 453,592     | 0.000454   | 1      | 16     | 2268   |



---



\### 🌡 Temperature



| From ↓ / To → | Celsius | Kelvin | Fahrenheit |

|---------------|---------|--------|------------|

| \*\*0 °C\*\*      | 0       | 273.15 | 32         |

| \*\*100 °C\*\*    | 100     | 373.15 | 212        |

| \*\*-40 °C\*\*    | -40     | 233.15 | -40        |



---



These tables are simplified examples – the program itself supports conversion between all listed units interactively.





Created with 💡 by Olga

