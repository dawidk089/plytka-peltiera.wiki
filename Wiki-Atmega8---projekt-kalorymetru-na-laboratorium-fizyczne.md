pinout - planowane obsadzenie pinów:
szary - transmisja danych
zielony - dozwolone piny
czerwony - stałe, niezmienne i ustalone podłaczenia urządzeń
niebieski - część zasilająca


***


1 - reset 
2, 3 - podłączenie przesyłu danych bluetooth
4, 5, 6 - nieużywane 
7, 8 - zasilanie
9, 10 - podłączenie kwarca taktującego ok. 11MHZ
11, 12, 13, 14 - , nieużywany
15, 16 - zarezerwowane pod PWM
17, 18, 19 - podłączenie programatora USBasp
20 - zasilanie ADC
21 - napięcie referencyjne
22 - zasilanie
23-28 - zarezerwowane pod ADC


***


OC - wyjscia PWM
ADC - wejście przetwornika analogowo-cyfrowego
VCC - zasilanie 4.5-5.5V
RxD, TxD - transmisja USART
SCK, MISO, MOSI - SPI - szeregowy interfejs urządzeń peryferyjnych -> programator USBasp
AVcc - zasilanie części C portów
AREF - napięcie porównawcze ADC
XTAL- wejścia na zewnętrzny kwarc taktujący
INT - wejście sygnału przerwań zewnętrznych 
RESET - wejście wywołania resetu mechaniczne oraz z programatora
T - wejście zewnętrznych sygnałów taktujących zegary
XCK -wejście zewnętrzne taktujące zegar USART
AIN - wejścia komparatora analogowego
ICP1 - wejście przechwytywania zegara T1 (nie wiem co to znaczy)
SCL, SDA - wejścia pinów IIC - transmisji między układami scalonymi


***


aliasy rejestrów:
/* Port D */
#define PIND    _SFR_IO8(0x10)
#define DDRD    _SFR_IO8(0x11)
#define PORTD    _SFR_IO8(0x12)

/* Port C */
#define PINC    _SFR_IO8(0x13)
#define DDRC    _SFR_IO8(0x14)
#define PORTC    _SFR_IO8(0x15)

/* Port B */
#define PINB    _SFR_IO8(0x16)
#define DDRB    _SFR_IO8(0x17)
#define PORTB    _SFR_IO8(0x18)
