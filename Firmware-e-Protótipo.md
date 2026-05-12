![alt](url)!

<img width="1920" height="1080" alt="Tarefa1 1-Codigo" src="https://github.com/user-attachments/assets/e38b1421-af00-4203-8da3-2dcf75f09b3a" />
<img width="1920" height="1080" alt="Tarefa1 1" src="https://github.com/user-attachments/assets/cf23f09d-0722-4a74-920d-e29c182dba4c" />
<img width="1920" height="1080" alt="Tarefa1 2" src="https://github.com/user-attachments/assets/4912eb04-6616-4dfd-bcd9-b51fd59fab05" />

# 1.3. Prototipação e Teste do Sensor LDR

Nesta etapa, realizamos a integração de um sensor de luminosidade LDR (Light Dependent Resistor) ao ESP32. O objetivo principal foi validar a leitura de sinais analógicos.

## O Divisor de Tensão

O LDR altera sua resistência de acordo com a intensidade de luz. Como o conversor Analógico-Digital (ADC) do ESP32 mede apenas tensão, foi necessário implementar um divisor de tensão utilizando um resistor fixo de 10kΩ permitindo que a variação de resistência do LDR resulte em uma variação de tensão proporcional no pino de entrada. Nesse caso o ESP32 converte valores digitais entre 0 e 4095 (resolução de 12 bits).

## Hardware e Conexões

A montagem foi realizada em protoboard utilizando os seguintes pinos:

* **VCC (3.3V):** Conectado a uma extremidade do LDR.
* **GPIO 15 (ADC):** Conectado ao ponto central entre o LDR e o resistor de 10kΩ.
* **GND:** Conectado à outra extremidade do resistor.

## Implementação do Firmware

O código foi desenvolvido via Arduino IDE e organizado no diretório `firmware/tarefa_ldr/`.

```cpp
#define LDR_PIN 15

void setup() {
  Serial.begin(115200);
  pinMode(LDR_PIN, INPUT);
  Serial.println("Sistema iniciado - Lendo luminosidade...");
}

void loop() {
  int valorLDR = analogRead(LDR_PIN);

  Serial.print("Valor Lido: ");
  Serial.println(valorLDR);

  delay(500);
}

```

## Resultados e Testes

O funcionamento foi validado através do Monitor Serial, observando a variação dos valores conforme a incidência de luz:

* **Ambiente Iluminado:** Valores altos (próximos de 4095).

<img width="329" height="301" alt="Tarefa1 3-Afastamento" src="https://github.com/user-attachments/assets/e3afdc35-cc18-41be-ac9e-7d00e9e3b441" />

* **Ambiente Escuro (Sensor coberto):** Valores baixos.

<img width="354" height="338" alt="Tarefa1 3-Aproximacao" src="https://github.com/user-attachments/assets/492b0d47-5bce-4551-bc6a-d2345b0eaf90" />


## Dificuldades e Soluções

* *Estrutura de Pastas no Repositório:* O repositório original não possuía a pasta firmware e o arquivo smartlamp.ino encontrava-se na raiz, dificultando a organização.
* *Solução:* Criação do diretório firmware utilizando mkdir -p e movimentação dos arquivos para dentro da nova estrutura, mantendo o repositório organizado.

## Contribuições

* **João Pedro Cantuária:** Montagem do circuito, desenvolvimento do firmware utilizando Arduino IDE e documentação técnica.

---
