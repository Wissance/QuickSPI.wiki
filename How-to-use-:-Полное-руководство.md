Основные фичи:
   1) Бит ориентированный интерфейс, т.е. идея состоит в том, чтобы можно было посылать число бит не кратное 8 (некоторые чипы имеют специфическое командное слово, передаваемое по SPI, которое может состоять из 6 или 7 бит и т.п.).
   2) Поддержка всех возможных вариантов порядка байт (LE - little endian (мл. байты в конце, т.е. 0 байт старший), BE - big endian, противоположность LE) и бит (MSB, LSB First , при MSB первый бит старший, при LSB - наоборот)
   3) Добавление настраиваемого числа экстра клоков после передачи данных пока активен CS (для внутренней синхронизации для некоторых чипов и датчиков.
   4) Два варианта SPI (см. ниже) Hard & Soft
   5) Настройка модуля через CPU (для софт SPI)

Сам проект поддерживает два варианта (но наиболее полно готов quick_spi_soft.v):

1) Софт SPI для случая, когда SPI запускается на кристаллах с процессорным ядром (Xilinx 7-серия, Cyclone V и т.п.)
Софт SPI файлы: quick_spi_soft.v (модуль), C++ код: QuickSPI.h QuickSpi.cpp. **Необходимо добавить С-порт для интеграции с Linux Kernel**

2) Хард SPI для случаев, когда SPI не имеет процессорного ядра, но когда необходимо работать по такому SPI c кристаллами типа Spartan 6, Cyclone III - IV и т.п.
Хард SPI файлы: quick_spi_hard.v (модуль).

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

Описание интерфейса:

    size_t QuickSPI::getControlSize();
    Метод возвращает размер блока управления.

    size_t QuickSPI::getBufferSize();
    Метод возвращает текущий размер буфера (одинаковый как для буфера чтения, так и для буфера записи).

    size_t QuickSPI::getWriteBufferStart();
    Метод возвращает индекс начала буфера записи.

    size_t QuickSPI::getWriteBufferEnd();
    Метод возвращает индекс конца буфера записи.

    size_t QuickSPI::getReadBufferStart();
    Метод возвращает индекс начала буфера чтения.

    size_t QuickSPI::getReadBufferEnd();
    Метод возвращает индекс конца буфера чтения.

    void* QuickSPI::getMemory();
    Метод возвращает указатель на первый байт памяти.

    void* QuickSPI::getWriteBuffer();
    Метод возвращает указатель на первый байт буфера записи.

    void* QuickSPI::getReadBuffer();
    Метод возвращает указатель на первый байт буфера чтения.

    unsigned char QuickSPI::getCPOL() const;
    Метод возвращает значение полярности клока (0 или 1).

    void QuickSPI::setCPOL(unsigned char pmCPOL);
    Метод задает значение полярности клока (0 или 1).

    unsigned char QuickSPI::getCPHA() const;
    Метод возвращает значение фазы клока (0 или 1).

    void QuickSPI::setCPHA(unsigned char pmCPHA);
    Метод задает значение фазы клока (0 или 1).

    bool QuickSPI::getBurst() const;
    Метод возвращает текущий статус burst режима (true - активен, false - неактивен).

    void QuickSPI::setBurst(bool pmBurst);
    Метод активирует, либо деактивирует burst режим (true - активен, false - неактивен).

    bool QuickSPI::getRead() const;
    Метод возвращает текущий статус чтения.

    void QuickSPI::setRead(bool pmRead);
    Метод активирует, либо деактивирует чтение (true - активно, false - неактивно).

    unsigned char QuickSPI::getSlave() const;
    Метод возвращает текущий slave номер.

    void QuickSPI::setSlave(unsigned char pmSlave);
    Метод задает текущий slave номер (от 0 до 255).

    unsigned char QuickSPI::getDivider() const;
    Метод возвращает текущий делитель клока.

    void QuickSPI::setDivider(unsigned char pmDivider);
    Метод задает текущий делитель клока.

	unsigned short getIncomingElementSize() const;
	void setIncomingElementSize(unsigned short pmIncomingElementSize);

	unsigned short getOutgoingElementSize() const;
	void setOutgoingElementSize(unsigned short pmOutgoingElementSize);

	unsigned short getNumIncomingElements() const;
	void setNumIncomingElements(unsigned short pmNumIncomingElements);

	unsigned short getNumOutgoingElements() const;
	void setNumOutgoingElements(unsigned short pmNumOutgoingElements);

	unsigned short getNumReadExtraToggles() const;
	void setNumReadExtraToggles(unsigned short pmNumReadExtraToggles);

	unsigned short getNumWriteExtraToggles() const;
	void setNumWriteExtraToggles(unsigned short pmNumWriteExtraToggles);
	void setIRQReceived(bool pmIRQReceived);

	void* getBaseAddress() const;
	void setBaseAddress(void* pmBaseAddress);

	static size_t computeNumBytesIncludingBitRemainder(size_t numBits);
	static size_t computeNumBytesExcludingBitRemainder(size_t numBits);
	static size_t computeBitRemainder(size_t numBits);

	static void copyBits(
			size_t numBits,
			const void* source,
			void* destination,
			size_t sourceStartBit,
			size_t destinationStartBit);

	void readBits(size_t numBits, void* buffer, size_t startBit);
	void writeBits(size_t numBits, const void* buffer, size_t startBit);

	static void reverseByteOrder(size_t numBytes, const void* source, void* destination);
	static void reverseBitOrder(
			size_t numBits,
			const void* source,
			void* destination,
			size_t sourceStartBit,
			size_t destinationStartBit);

	size_t QuickSPI::computeNumIncomingBytes() const;
	size_t QuickSPI::computeNumOutgoingBytes() const;

	void QuickSPI::startTransaction();
	void QuickSPI::syncMemory();