---
title: "STM32: Układ pomiarowy z OLED i BME280 – uruchomienie"
description: "Układ pomiarowy z mikrokontrolerem STM32, wyświetlaczem OLED i czujnikiem BME280."
date: 2026-12-20 23:00:00 +0100
categories: [Systemy wbudowane, STM32]
tags: [stm32, i2c, bme280, oled]
---

W tym wpisie pokazana jest budowa i uruchomienie układu pomiarowego opartego na płytce NUCLEO-G431KB. Układ mierzy temperaturę, wilgotność względną i ciśnienie atmosferyczne przy użyciu czujnika BME280 oraz wyświetla wyniki na wyświetlaczu OLED. Oba moduły podłączone są do wspólnej magistrali I2C.

Układ wykonany jest na płytce stykowej (breadboard) i zasilany z akumulatora. Do konfiguracji i programowania STM32 wykorzystane są CubeMX i CubeIDE, podobnie jak we [wcześniejszym wpisie dotyczącym GPIO](/posts/stm32-led-button-gpio-blocking-mode/).


![Działający system pomiarowy](/assets/posts/stm32-oled-bme280-measurement-system/photos/framed/breadboard-01-prototype-closeup.webp)
*Uruchomiony układ z mikrokontrolerem STM32, wyświetlaczem OLED i czujnikiem BME280.*

---

## Budowa układu

Układ składa się z dwóch części:

- zasilanie: akumulator Li-Po (litowo-polimerowy), moduł ładowania TP4056 i przetwornica DC/DC typu buck-boost Pololu S7V8F5 o napięciu wyjściowym 5 V,
- pomiar i wyświetlanie: płytka NUCLEO-G431KB, czujnik BME280 i wyświetlacz OLED.

Przetwornica wytwarza napięcie 5 V, z którego zasilana jest płytka Nucleo. Czujnik i wyświetlacz zasilane są napięciem 3,3 V z płytki Nucleo. Zegar mikrokontrolera pracuje z częstotliwością 16 MHz (w celu ograniczenia poboru energii), a magistrala I2C1 z częstotliwością 100 kHz (tryb standardowy).

Napięcie z przetwornicy podawane jest na pin 5V (nie VIN). Pin 5V umożliwia zasilanie płytki Nucleo bezpośrednio stabilizowanym napięciem 5 V, które dostarcza przetwornica. Wejście VIN wymaga wyższego napięcia, ponieważ jest ono doprowadzane do stabilizatora 5 V znajdującego się na płytce Nucleo.

![Schemat blokowy układu](/assets/posts/stm32-oled-bme280-measurement-system/figs-tex/stm32-block-diagram.svg)
*Schemat blokowy układu.*

Na płytce zamontowane są również przyciski i diody LED, których obsługa programowa nie wchodzi w zakres tego etapu.

---

## Wykaz elementów (BOM)

BOM (ang. *Bill of Materials*) obejmuje elementy przygotowane do budowy prototypu.

| Lp. | Element | Model / specyfikacja | Liczba |
| --: | --- | --- | --: |
| 1 | Płytka mikrokontrolera | ST NUCLEO-G431KB | 1 |
| 2 | Czujnik temperatury, wilgotności i ciśnienia | BME280, I2C/SPI, 3,3 V | 1 |
| 3 | Wyświetlacz OLED | 1,3″, 128 × 64 px, I2C, 4-pin, prawdopodobnie SH1106 | 1 |
| 4 | Moduł ładowania akumulatora z zabezpieczeniem | TP4056 | 1 |
| 5 | Przetwornica DC/DC buck-boost | Pololu S7V8F5, 5 V | 1 |
| 6 | Akumulator Li-Po | Akyga LP475085, 3,7 V, 2500 mAh | 1 |
| 7 | Płytka stykowa przezroczysta | Breadboard 800 pinów | 1 |
| 8 | Przyciski monostabilne | Tact switch | 4 |
| 9 | Kondensatory o niskiej rezystancji szeregowej (Low ESR) | 470 µF / 25 V | |
| 10 | Rezystory podciągające I2C | 10 kΩ | 2 |
| 11 | Złącze śrubowe | Dwutorowe | 1 |
| 12 | Przewody połączeniowe | Jumper wires | wg potrzeb |

Kondensatory ESR nie są jeszcze podłączone w układzie pokazanym na zdjęciach.

Moduł BME280 wymagał przylutowania złącza pinowego przed umieszczeniem na płytce stykowej.

<div style="display: flex; gap: 1%; align-items: flex-start;">
  <div style="width: 32.66%;">
    <img src="/assets/posts/stm32-oled-bme280-measurement-system/photos/framed/breadboard-03-bme280-preparation.webp" alt="Przygotowanie modułu BME280 do lutowania" style="width: 100%; height: auto;">
  </div>
  <div style="width: 32.66%;">
    <img src="/assets/posts/stm32-oled-bme280-measurement-system/photos/framed/breadboard-04-bme280-before-soldering.webp" alt="Złącze BME280 przed lutowaniem" style="width: 100%; height: auto;">
  </div>
  <div style="width: 32.66%;">
    <img src="/assets/posts/stm32-oled-bme280-measurement-system/photos/framed/breadboard-05-bme280-after-soldering.webp" alt="Złącze BME280 po lutowaniu" style="width: 100%; height: auto;">
  </div>
</div>
*Przygotowanie modułu BME280, przed i po lutowaniu wyprowadzeń.*

---

## Schemat połączeń

Schemat obejmuje układ zasilania, płytkę Nucleo, OLED i BME280.

![Schemat elektryczny układu](/assets/posts/stm32-oled-bme280-measurement-system/figs-tex/stm32-circuit-diagram.svg)
*Schemat elektryczny układu.*


### 1. Zasilanie

Akumulator Li-Po podłączony jest do zacisków B+ i B− modułu ładowarki TP4056. Moduł zawiera układ ładowania i zabezpieczenie akumulatora (przed przeładowaniem, nadmiernym rozładowaniem, przeciążeniem i zwarciem). Zaciski OUT+ i OUT− podłączone są odpowiednio do wejść VIN i GND przetwornicy Pololu S7V8F5.

Przed podłączeniem płytki Nucleo warto sprawdzić, czy napięcie na wyjściu przetwornicy wynosi 5 V. Napięcie to doprowadzone jest do górnej szyny zasilającej płytki stykowej, a następnie do pinu 5V Nucleo (złącze CN3, pin 4). Nie jest to pin VIN płytki Nucleo, który przeznaczony jest do zasilania wyższym napięciem (obniżanym i stabilizowanym na płytce do 5 V).

Napięcie z pinu 3V3 Nucleo (złącze CN3, pin 14) doprowadzone jest do dolnej szyny zasilającej płytki stykowej. Masy (GND) obu szyn zasilających są ze sobą połączone. Zacisku B− modułu TP4056 nie należy zwierać z OUT−, ponieważ powoduje to pominięcie układu zabezpieczenia akumulatora.

Wyłącznik S1 pomiędzy modułem TP4056 i przetwornicą umożliwia odłączenie zasilania układu na czas ładowania akumulatora.

Możliwe są następujące tryby pracy:

- zasilanie akumulatorowe – S1 zamknięty,
- ładowanie akumulatora przez USB-C modułu TP4056 – S1 otwarty,
- zasilanie i programowanie przez USB płytki Nucleo – wyjście przetwornicy odłączone od szyny 5V.

Jednoczesne zasilanie układu i ładowanie akumulatora nie jest zalecane, ponieważ moduł TP4056 nie ma układu rozdzielającego prąd ładowania i prąd obciążenia (power path).

Podczas ładowania moduł TP4056 nagrzewa się. W celu ograniczenia nagrzewania można zastosować radiator. Można też zmniejszyć prąd ładowania, wylutowując rezystor RPROG i zastępując go rezystorem o większej rezystancji (np. 2,4 kΩ zamiast 1,2 kΩ, co zmniejsza prąd ładowania z 1000 mA do 500 mA).

### 2. Magistrala I2C

Zastosowana jest jedna magistrala I2C1 z dwoma urządzeniami (OLED i BME280). Adresy podane są w postaci 7-bitowej.

| Sygnał | NUCLEO-G431KB | OLED | BME280 |
| --- | --- | --- | --- |
| SCL | PA15 (CN4, pin 8) | SCL | SCL |
| SDA | PB7 (CN4, pin 7) | SDA | SDA |
| +3V3 | CN3, pin 14 | VCC | VCC |
| GND | CN3, pin 2 | GND | GND |
| Adres I2C | – | `0x3C` | `0x76` |

Linie SDA (dane) i SCL (zegar) podciągnięte są do +3V3 przez dwa rezystory 10 kΩ (pull-up), po jednym na każdą linię. Rezystory są potrzebne ze względu na pracę linii I2C w trybie open-drain.

W przypadku BME280 do wyboru interfejsu I2C i adresu `0x76` służą dodatkowe wyprowadzenia: CSB należy połączyć z +3V3, a SDO z GND. Na prototypie czujnik działał przy podłączeniu czterech przewodów (VCC, GND, SCL, SDA). Na schemacie pokazano również połączenia CSB i SDO zgodne z dokumentacją czujnika.

![Widok układu na płytce stykowej](/assets/posts/stm32-oled-bme280-measurement-system/photos/framed/breadboard-02-prototype-overview.webp)

---

## Konfiguracja projektu w CubeMX

Do konfiguracji wykorzystywany jest [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html), a do kompilacji i programowania [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html).

### 1. Utworzenie projektu

W CubeMX wybieramy `New Project` → `Board Selector`, a następnie płytkę NUCLEO-G431KB (STM32G431KBT6).

![Wybór płytki w CubeMX](/assets/posts/stm32-oled-bme280-measurement-system/screenshots/stm32-01-cubemx-board-selector.webp)

W oknie `Board Project Options` pozostawiamy obsługę diody LD2 oraz Virtual Com Port. Opcja generowania kodu demonstracyjnego (`Generate demonstration code`) jest wyłączona.

![Opcje projektu płytki Nucleo](/assets/posts/stm32-oled-bme280-measurement-system/screenshots/stm32-02-cubemx-board-project-options.webp)

### 2. Konfiguracja I2C1

W zakładce `Pinout & Configuration` włączamy `Connectivity` → `I2C1` → `I2C`.

W `Parameter Settings` pozostawiamy ustawienia domyślne: Standard Mode (100 kHz), adresowanie 7-bitowe, włączony filtr analogowy i filtr cyfrowy o wartości 0.

![Konfiguracja I2C1 w CubeMX](/assets/posts/stm32-oled-bme280-measurement-system/screenshots/stm32-03-cubemx-i2c-configuration.webp)

W `GPIO Settings` ustawiamy konfigurację pinów:

- PA15 → I2C1_SCL,
- PB7 → I2C1_SDA,
- GPIO mode → Alternate Function Open Drain,
- GPIO Pull-up/Pull-down → No pull-up and no pull-down,
- Maximum output speed → Low.

Rezystory pull-up zastosowane są na płytce stykowej.

![Konfiguracja GPIO magistrali I2C1](/assets/posts/stm32-oled-bme280-measurement-system/screenshots/stm32-04-cubemx-i2c-gpio-settings.webp)

### 3. Konfiguracja zegara

W zakładce `Clock Configuration` jako źródło zegara systemowego (System Clock Mux) wybieramy HSI (ang. *High-Speed Internal*), 16 MHz, zamiast PLLCLK (170 MHz).

![Konfiguracja zegara mikrokontrolera](/assets/posts/stm32-oled-bme280-measurement-system/screenshots/stm32-05-cubemx-clock-configuration.webp)

Zmniejszenie częstotliwości zegara ma na celu ograniczenie poboru prądu.

Po zmianie częstotliwości zegara CubeMX automatycznie aktualizuje parametr `Timing` magistrali I2C1. Częstotliwość SCL pozostaje ustawiona na 100 kHz.

### 4. Generowanie kodu

W zakładce `Project Manager` ustawiamy:

- Project Name → OLED_BME280,
- Toolchain / IDE → STM32CubeIDE,
- Application Structure → Advanced,
- Generate Under Root.

![Ustawienia projektu w CubeMX](/assets/posts/stm32-oled-bme280-measurement-system/screenshots/stm32-06-cubemx-project-settings.webp)

W `Code Generator` pozostawiamy włączoną opcję *Keep User Code when re-generating*. Następnie wybieramy `Generate Code`. Konfiguracja zapisywana jest w pliku `OLED_BME280.ioc`. Po wygenerowaniu kodu wybieramy `Open Project` i przechodzimy do środowiska STM32CubeIDE.

---

## Konfiguracja środowiska STM32CubeIDE

W CubeIDE otwieramy wygenerowany projekt OLED_BME280. Kod aplikacji znajduje się w katalogu `Core/Src`, a pliki nagłówkowe w `Core/Inc`.

![Projekt OLED_BME280 w CubeIDE](/assets/posts/stm32-oled-bme280-measurement-system/screenshots/stm32-07-cubeide-project-open.webp)

Do wyświetlania pomiarów z częścią ułamkową wykorzystywana jest funkcja `snprintf`. W ustawieniach projektu należy włączyć obsługę liczb zmiennoprzecinkowych dla funkcji z rodziny printf:

`Properties` → `C/C++ Build` → `Settings` → `Tool Settings` → `MCU/MPU Settings` → `Use float with printf from newlib-nano (-u _printf_float)`.

![Włączenie obsługi liczb zmiennoprzecinkowych w printf](/assets/posts/stm32-oled-bme280-measurement-system/screenshots/stm32-08-cubeide-printf-float.webp)

Kompilację wykonujemy za pomocą *Build Project* (Ctrl+B). Kompilacja nie wgrywa programu do mikrokontrolera. Do wgrania i uruchomienia programu służy *Run* (zielony trójkąt na pasku narzędzi), z wykorzystaniem wbudowanego ST-LINK (programatora i debuggera STM32).

Własny kod umieszczamy w pliku `main.c` pomiędzy odpowiednimi znacznikami `USER CODE BEGIN` i `USER CODE END` (kod pomiędzy tymi znacznikami jest zachowywany podczas ponownego generowania kodu w CubeMX).

---

## Integracja biblioteki i uruchomienie wyświetlacza OLED

Wykorzystana jest biblioteka [stm32-ssd1306](https://github.com/afiskon/stm32-ssd1306), która obsługuje również wybrane kontrolery zgodne z SSD1306.

Z katalogu `ssd1306` biblioteki kopiujemy pliki:

- do `Core/Inc`: `ssd1306.h`, `ssd1306_fonts.h`, `ssd1306_conf_template.h` (zmieniamy nazwę na `ssd1306_conf.h`),
- do `Core/Src`: `ssd1306.c`, `ssd1306_fonts.c`.

W pliku `ssd1306_conf.h` ustawiamy rodzinę mikrokontrolera, interfejs, adres oraz orientację obrazu. Poniżej przedstawiono istotne ustawienia.

``` c
#define STM32G4
#define SSD1306_USE_I2C
#define SSD1306_I2C_PORT        hi2c1
#define SSD1306_I2C_ADDR        (0x3C << 1)
#define SSD1306_MIRROR_VERT
#define SSD1306_MIRROR_HORIZ
#define SSD1306_INCLUDE_FONT_7x10
#define SSD1306_X_OFFSET 2
```

Domyślna rozdzielczość biblioteki to 128 × 64 px. Definicje MIRROR odwracają obraz w obu osiach (obrót o 180°), a X_OFFSET przesuwa obraz o dwie kolumny. Adres I2C przesunięty jest w lewo o jeden bit zgodnie z formatem adresowania używanym przez STM32 HAL.

W sekcji `USER CODE BEGIN Includes` pliku `main.c` dodajemy:

``` c
#include "ssd1306.h"
#include "ssd1306_fonts.h"
```

Pierwszy test wykonujemy dla samego wyświetlacza. W sekcji `USER CODE BEGIN 2` (po inicjalizacji I2C1) umieszczamy kod wyświetlający komunikat testowy:

``` c
ssd1306_Init();
ssd1306_Fill(Black);
ssd1306_SetCursor(0, 0);
ssd1306_WriteString("BME Hello STM32", Font_7x10, White);
ssd1306_UpdateScreen();
```

Funkcja `ssd1306_UpdateScreen` przesyła zawartość bufora obrazu do wyświetlacza. Po kompilacji i wgraniu programu sprawdzamy wyświetlany tekst.

---

## Integracja biblioteki i uruchomienie czujnika BME280

Do obsługi czujnika wykorzystana jest biblioteka [BME280 SensorAPI firmy Bosch](https://github.com/boschsensortec/BME280_SensorAPI).

Pliki `bme280.h` oraz `bme280_defs.h` kopiujemy do `Core/Inc`, a plik `bme280.c` do `Core/Src`.

![Struktura projektu po dodaniu bibliotek OLED i BME280](/assets/posts/stm32-oled-bme280-measurement-system/screenshots/stm32-09-cubeide-project-structure.webp)

### 1. Zmienne i funkcje komunikacyjne

Do sekcji `USER CODE BEGIN Includes` dodajemy:

``` c
#include "bme280.h"
```

W sekcji `USER CODE BEGIN PV` definiujemy zmienne:

``` c
struct bme280_dev bme;
struct bme280_data bme_data;
uint8_t bme_address = BME280_I2C_ADDR_PRIM;

struct bme280_settings bme_settings;
char text[32];
```

Stała `BME280_I2C_ADDR_PRIM` odpowiada adresowi `0x76`.

Biblioteka Bosch wymaga podania funkcji odczytu, zapisu i opóźnienia dla zastosowanej platformy sprzętowej. W sekcji `USER CODE BEGIN 0` umieszczamy:

``` c
static int8_t bme_i2c_read(uint8_t reg_addr, uint8_t *reg_data, uint32_t len, void *intf_ptr)
{
    uint8_t addr = *(uint8_t *)intf_ptr;

    return HAL_I2C_Mem_Read(&hi2c1, addr << 1, reg_addr, I2C_MEMADD_SIZE_8BIT, reg_data, len, 100) == HAL_OK ? 0 : -1;
}

static int8_t bme_i2c_write(uint8_t reg_addr, const uint8_t *reg_data, uint32_t len, void *intf_ptr)
{
    uint8_t addr = *(uint8_t *)intf_ptr;

    return HAL_I2C_Mem_Write(&hi2c1, addr << 1, reg_addr, I2C_MEMADD_SIZE_8BIT, (uint8_t *)reg_data, len, 100) == HAL_OK ? 0 : -1;
}

static void bme_delay_us(uint32_t period, void *intf_ptr)
{
    (void)intf_ptr;
    HAL_Delay((period + 999) / 1000);
}
```

Funkcje `HAL_I2C_Mem_Read` i `HAL_I2C_Mem_Write` realizują komunikację z rejestrami czujnika. Funkcja `bme_delay_us` zamienia wymagane opóźnienie w mikrosekundach na milisekundy, zaokrąglając je w górę.

### 2. Inicjalizacja czujnika

W sekcji `USER CODE BEGIN 2`, po inicjalizacji OLED, dodajemy konfigurację interfejsu biblioteki, inicjalizację BME280 i wyświetlenie wyniku testu:

``` c
bme.intf = BME280_I2C_INTF;
bme.intf_ptr = &bme_address;
bme.read = bme_i2c_read;
bme.write = bme_i2c_write;
bme.delay_us = bme_delay_us;

int8_t result = bme280_init(&bme);

ssd1306_Fill(Black);
ssd1306_SetCursor(0, 0);

if (result == BME280_OK)
{
    ssd1306_WriteString("BME280 OK", Font_7x10, White);
}
else
{
    ssd1306_WriteString("BME280 ERROR", Font_7x10, White);
}

ssd1306_UpdateScreen();
```

Komunikat `BME280 OK` oznacza, że inicjalizacja czujnika zakończyła się prawidłowo. W przypadku błędu wyświetlany jest komunikat `BME280 ERROR`.

### 3. Konfiguracja pomiarów

Dalszy kod w tej samej sekcji (po teście inicjalizacji):

``` c
bme_settings.osr_t = BME280_OVERSAMPLING_1X;
bme_settings.osr_p = BME280_OVERSAMPLING_1X;
bme_settings.osr_h = BME280_OVERSAMPLING_1X;
bme_settings.filter = BME280_FILTER_COEFF_OFF;
bme_settings.standby_time = BME280_STANDBY_TIME_1000_MS;

if (result == BME280_OK)
{
    result = bme280_set_sensor_settings(BME280_SEL_ALL_SETTINGS, &bme_settings, &bme);

    if (result == BME280_OK)
    {
        result = bme280_set_sensor_mode(BME280_POWERMODE_NORMAL, &bme);
    }
}
```

Temperatura, ciśnienie i wilgotność mierzone są z nadpróbkowaniem 1× (oversampling). Filtr IIR jest wyłączony. Czujnik pracuje w trybie normalnym (normal mode), z czasem standby równym 1000 ms pomiędzy cyklami pomiarowymi.

---

## Oprogramowanie systemu pomiarowego

Odczyt i wyświetlanie wyników pomiarów realizowane są w pętli głównej `while (1)`, w sekcji `USER CODE BEGIN 3`. Na tym etapie zastosowano tryb blokujący (ang. *blocking mode*). Poniżej przedstawiono kod tej aplikacji.

``` c
if (result == BME280_OK && bme280_get_sensor_data(BME280_ALL, &bme_data, &bme) == BME280_OK)
{
    ssd1306_Fill(Black);

    ssd1306_SetCursor(4, 4);
    snprintf(text, sizeof(text), "T: %.1f ", bme_data.temperature);
    ssd1306_WriteString(text, Font_7x10, White);

    uint8_t x = 4 + strlen(text) * 7;

    ssd1306_DrawCircle(x + 3, 6, 2, White);
    ssd1306_SetCursor(x + 7, 4);
    ssd1306_WriteString("C", Font_7x10, White);

    ssd1306_SetCursor(4, 24);
    snprintf(text, sizeof(text), "H: %.1f %%", bme_data.humidity);
    ssd1306_WriteString(text, Font_7x10, White);

    ssd1306_SetCursor(4, 44);
    snprintf(text, sizeof(text), "P: %.1f hPa", bme_data.pressure / 100.0);
    ssd1306_WriteString(text, Font_7x10, White);

    ssd1306_UpdateScreen();
}

HAL_Delay(1000);
```

Do formatowania tekstu wykorzystywana jest funkcja `snprintf`, a do obliczenia długości tekstu funkcja `strlen`. Dla tych funkcji należy dołączyć w sekcji `USER CODE BEGIN Includes` nagłówki `<stdio.h>` i `<string.h>`.

Temperatura podawana jest w °C, wilgotność względna w %, a ciśnienie w hPa (wartość otrzymana z biblioteki w Pa dzielona jest przez 100). Wartości wyświetlane są z jednym miejscem po przecinku.

Znak stopnia rysowany jest jako okrąg za pomocą `ssd1306_DrawCircle`. Jego położenie zależy od długości tekstu z temperaturą. Zastosowana czcionka ma szerokość 7 px.

Aktualizacja wyświetlacza wykonywana jest po poprawnym odczycie czujnika. Pętla zawiera opóźnienie `HAL_Delay(1000)` (tryb blokujący), a więc kolejne odczyty wykonywane są w odstępach około jednej sekundy.

---

## Weryfikacja działania prototypu

Wykonano następujące testy:

- sprawdzenie napięcia 5 V na wyjściu przetwornicy przed podłączeniem Nucleo,
- kompilacja projektu i wgranie programu do STM32,
- wyświetlenie tekstu testowego `Hello STM32`,
- inicjalizacja czujnika BME280 i komunikat `BME280 OK`,
- odczyt trzech wielkości mierzonych i cykliczna aktualizacja OLED.

Przykładowe wyniki widoczne na zdjęciu we wstępie: temperatura 23,3 °C, wilgotność względna 44,7% i ciśnienie atmosferyczne 989,0 hPa. Test potwierdza działanie toru pomiarowego i wyświetlania. Nie jest to sprawdzenie dokładności pomiarów.

---

## Podsumowanie

Uruchomienie systemu pomiarowego zostało zakończone.

Kolejne etapy mogą obejmować uporządkowanie struktury kodu, obsługę przycisków do zmiany informacji wyświetlanych na OLED, przejście z trybu blokującego na obsługę zdarzeń z wykorzystaniem przerwań i timerów sprzętowych, optymalizację zużycia energii, pomiary poboru prądu, pomiary czasu pracy z akumulatora.

## Dokumentacja

- [STMicroelectronics – NUCLEO-G431KB, instrukcja UM2397](https://www.st.com/resource/en/user_manual/dm00493601-stm32g4-nucleo-32-board-mb1430-stmicroelectronics.pdf)
- [Bosch Sensortec – BME280, dokumentacja techniczna](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf)
- [Pololu – S7V8F5](https://www.pololu.com/product/2123)
- [Top Power – TP4056](https://www.toppwr.com/eproduct/view.php?id=478)
