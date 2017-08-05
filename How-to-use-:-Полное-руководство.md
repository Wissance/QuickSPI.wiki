Основные фичи:
   1) Бит ориентированный интерфейс, т.е. идея состоит в том, чтобы можно было посылть число бит не кратное 8 (некоторые чипы имеют специфическое коммандное слово, передаваемое по SPI, которое может состоять из 6 или 7 бит и т.п.).
   2) Поддержка всех возможных вариантов порядка байт (LE - little endin (мл. байты в конце, т.е. 0 байт старший), BE - big endian, противоположность LE) и бит (MSB, LSB First , при MSB первый бит старший, при LSB - наооборот)
   3) Добавление настраиваемомго числа экстра клоков после передачи данных пока активен CS (для внутренней синхронизации для некоторых чипов и датчиков.
   4) Два варианта SPI (см. ниже) Hard & Soft
   5) Настройка модуля через CPU (для софт SPI)

Сам проект поддерживает два варианта (но наиболее полно готов quick_spi_soft.v):

1) Софт SPI для случая, когда SPI запускается на кристаллах с процессорным ядром (Xilinx 7-серия, Cyclone V и т.п.)
Софт SPI файлы: quick_spi_soft.v (модуль), C++ код: QuickSPI.h QuickSpi.cpp. **Необходимо добавить С-порт для интеграции с Linux Kernel**

2) Хард SPI для случаев, когда SPI не имеет процессорного ядра, но когда необходимо работать по такому SPI c кристаллами типа Spartan 6, Cyclone III - IV и т.п.
Хард SPI файлвы: quick_spi_hard.v (модуль).

Использование Hard SPI сводится к подцеплению 6 линий () этого модуля и параметризацию модуля в коде, ничего сложного.

Использование Soft SPI: 

    QuickSPI spi;
    spi.setBaseAddress(reinterpret_cast<void*>(0x43C30000));
    spi.setCPOL(0);
    spi.setCPHA(0);
    spi.setDivider(2);
    spi.setSlave(0);
    spi.setRead(true);
    spi.setOutgoingElementSize(16);
    spi.setIncomingElementSize(9);
    spi.setNumOutgoingElements(1);
    spi.setNumWriteExtraToggles(5);

    unsigned char outgoingBuffer[2] = {1,15};
    spi.writeBits(16, outgoingBuffer, 0);
    spi.startTransaction();
    
    unsigned char incomingBuffer[2] = {0};
    spi.readBits(9, incomingBuffer);