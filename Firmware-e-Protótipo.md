![alt](url)!

Descrever as configurações realizadas na Arduino IDE (placa, porta, etc.).

Incluir um print da tela do Monitor Serial mostrando a mensagem de sucesso.

Listar as dificuldades encontradas (ex: driver da placa, permissões da porta serial) e as soluções aplicadas.

Enumerar as contribuições de cada integrante.
Joao
Tiago
<img width="1920" height="1080" alt="Tarefa1 1-Codigo" src="https://github.com/user-attachments/assets/e38b1421-af00-4203-8da3-2dcf75f09b3a" />
<img width="1920" height="1080" alt="Tarefa1 1" src="https://github.com/user-attachments/assets/cf23f09d-0722-4a74-920d-e29c182dba4c" />
<img width="1920" height="1080" alt="Tarefa1 2" src="https://github.com/user-attachments/assets/4912eb04-6616-4dfd-bcd9-b51fd59fab05" />
<img width="1920" height="1080" alt="Tarefa1 3-Baixo" src="https://github.com/user-attachments/assets/cd24df09-d04a-42a2-81f6-c9c372a746d7" />
<img width="1920" height="1080" alt="Tarefa1 3" src="https://github.com/user-attachments/assets/40a29b9c-a332-4e40-b4a0-994132e532df" />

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
/* 
 * Tarefa 1.3 - Monitoramento de Luminosidade
 * Leitura analógica via GPIO 15
 */

#define LDR_PIN 15

void setup() {
  Serial.begin(115200);
  pinMode(LDR_PIN, INPUT);
  Serial.println("Sistema iniciado - Lendo luminosidade...");
}

void loop() {
  // Realiza a leitura analógica (0 a 4095)
  int valorLDR = analogRead(LDR_PIN);

  Serial.print("Valor Lido: ");
  Serial.println(valorLDR);

  delay(500);
}

```

## Resultados e Testes

O funcionamento foi validado através do Monitor Serial, observando a variação dos valores conforme a incidência de luz:

* **Ambiente Iluminado:** Valores altos (próximos de 4095).

> **[ADICIONAR AQUI: Print do Monitor Serial com luz]**

* **Ambiente Escuro (Sensor coberto):** Valores baixos.

> **[ADICIONAR AQUI: Print do Monitor Serial no escuro]**

## Dificuldades e Soluções

* *Estrutura de Pastas no Repositório:* O repositório original não possuía a pasta firmware e o arquivo smartlamp.ino encontrava-se na raiz, dificultando a organização.
* *Solução:* Criação do diretório firmware utilizando mkdir -p e movimentação dos arquivos para dentro da nova estrutura, mantendo o repositório organizado.

## Contribuições

* **João Pedro Cantuária:** Montagem do circuito, desenvolvimento do firmware utilizando Arduino IDE e documentação técnica.

---
