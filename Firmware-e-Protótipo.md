![alt](url)!

<img width="1920" height="1080" alt="Tarefa1 1-Codigo" src="https://github.com/user-attachments/assets/e38b1421-af00-4203-8da3-2dcf75f09b3a" />
<img width="1920" height="1080" alt="Tarefa1 1" src="https://github.com/user-attachments/assets/cf23f09d-0722-4a74-920d-e29c182dba4c" />
<img width="1920" height="1080" alt="Tarefa1 2" src="https://github.com/user-attachments/assets/4912eb04-6616-4dfd-bcd9-b51fd59fab05" />

# 1.3. Prototipação e Teste do Sensor LDR

Nesta etapa, realizamos a integração de um sensor de luminosidade LDR (Light Dependent Resistor) ao ESP32. O objetivo principal foi validar a leitura de sinais analógicos.

## 1.3.1 O Divisor de Tensão

O LDR altera sua resistência de acordo com a intensidade de luz. Como o conversor Analógico-Digital (ADC) do ESP32 mede apenas tensão, foi necessário implementar um divisor de tensão utilizando um resistor fixo de 10kΩ permitindo que a variação de resistência do LDR resulte em uma variação de tensão proporcional no pino de entrada. Nesse caso o ESP32 converte valores digitais entre 0 e 4095 (resolução de 12 bits).

## 1.3.2 Hardware e Conexões

A montagem foi realizada em protoboard utilizando os seguintes pinos:

* **VCC (3.3V):** Conectado a uma extremidade do LDR.
* **GPIO 15 (ADC):** Conectado ao ponto central entre o LDR e o resistor de 10kΩ.
* **GND:** Conectado à outra extremidade do resistor.

## 1.3.3 Implementação do Firmware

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

## 1.3.4 Resultados e Testes

O funcionamento foi validado através do Monitor Serial, observando a variação dos valores conforme a incidência de luz:

* **Ambiente Iluminado:** Valores altos (próximos de 4095).

<img width="329" height="301" alt="Tarefa1 3-Afastamento" src="https://github.com/user-attachments/assets/e3afdc35-cc18-41be-ac9e-7d00e9e3b441" />

* **Ambiente Escuro (Sensor coberto):** Valores baixos.

<img width="354" height="338" alt="Tarefa1 3-Aproximacao" src="https://github.com/user-attachments/assets/492b0d47-5bce-4551-bc6a-d2345b0eaf90" />


## 1.3.5 Dificuldades e Soluções

* *Estrutura de Pastas no Repositório:* O repositório original não possuía a pasta firmware e o arquivo smartlamp.ino encontrava-se na raiz, dificultando a organização.
* *Solução:* Criação do diretório firmware utilizando mkdir -p e movimentação dos arquivos para dentro da nova estrutura, mantendo o repositório organizado.

## 1.3.6 Contribuições

* **João Pedro Cantuária:** Montagem do circuito, desenvolvimento do firmware utilizando Arduino IDE e documentação técnica.


# 1.4. Implementação do Firmware e Protocolo de Comunicação

Nesta tarefa implementamos o firmware que opera com um protocolo de comunicação serial padronizado, permitindo o controle remoto e monitoramento autônomo do dispositivo utilizando o LDR.

## 1.4.1. Funcionamento do Protocolo

O SmartLamp comunica-se via Serial (115200 baud) utilizando comandos de texto terminados em `\n`. O sistema processa requisições de controle do LED e de configuração do limiar (threshold) de ativação.

### Comandos Implementados:

* `SET_LED X`: Ajusta o brilho (0-100).
* `GET_LED`: Retorna o brilho atual.
* `GET_LDR`: Retorna a luminosidade atual (0-100).
* `SET_THRESHOLD X`: Define o ponto de ativação automática.
* `GET_THRESHOLD`: Retorna o valor do limiar configurado.

## 1.4.2. Código-Fonte Completo (`smartlamp.ino`)

O firmware foi desenvolvido para não utilizar a função `delay()` que é bloqueante. Desta forma uma função não-bloqueante chamada `millis()`, garantindo que o envio periódico de dados a cada 2 segundos não interrompa a recepção de comandos via Serial.

```cpp

// --- Definição de Pinos e Variáveis ---
#define LED_PIN 2      
#define LDR_PIN 15     

int ledValue = 0;           // Intensidade (0-100)
int thresholdValue = 50;    // Limiar de ativação (0-100)
const int ldrMax = 4095;    // Valor maximo lido

unsigned long previousMillis = 0; 
const long interval = 2000; // Intervalo de 2 segundos

void setup() 
{
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  pinMode(LDR_PIN, INPUT);
  
  Serial.printf("SmartLamp Initialized.\n");
  
  ledUpdate(); // Garante o estado inicial do LED
}

void loop() 
{
  // Leitura dos comandos da Serial
  if (Serial.available() > 0) 
  {
    String cmd = Serial.readStringUntil('\n');
    cmd.trim(); 
   
    if (cmd.length() > 0) 
    {
      processCommand(cmd); 
    }
  }

  unsigned long currentMillis = millis();
  if (currentMillis - previousMillis >= interval) 
  {
    previousMillis = currentMillis;
    
    int currentLDR = ldrGetValue(); // Passo 5
    
    // Envio automático do valor do LDR normalizado
    Serial.print("RES GET_LDR ");
    Serial.println(currentLDR);

    // Ativação automática caso limiar seja ultrapassado
    if (currentLDR > thresholdValue) 
    {
      ledValue = 100;
    } 
    else 
    {
      ledValue = 0;
    }
    
    ledUpdate();
    
  }
}


void processCommand(String cmd) 
{
  if (cmd.startsWith("SET_LED ")) 
  {
    int val = cmd.substring(8).toInt();
    if (val >= 0 && val <= 100) 
    {
      ledValue = val;
      ledUpdate();
      Serial.println("RES SET_LED 1");
    } 
    else 
    {
      Serial.println("RES SET_LED -1");
    }
  } 
  else if (cmd == "GET_LED") 
  {
    Serial.print("RES GET_LED ");
    Serial.println(ledValue);
  } 
  else if (cmd == "GET_LDR") 
  {
    Serial.print("RES GET_LDR ");
    Serial.println(ldrGetValue());
  } 
  else if (cmd.startsWith("SET_THRESHOLD ")) 
  {
    int val = cmd.substring(14).toInt();
    if (val >= 0 && val <= 100) 
    {
      thresholdValue = val;
      Serial.println("RES SET_THRESHOLD 1");
    }
    else 
    {
      Serial.println("RES SET_THRESHOLD -1");
    }
  } 
  else if (cmd == "GET_THRESHOLD") 
  {
    Serial.print("RES GET_THRESHOLD ");
    Serial.println(thresholdValue);
  } 
  else 
  {
    Serial.println("ERR Unknown command.");
  }
}

void ledUpdate() 
{
  // Converte o PWM dos valores de 0-100 para 0-255
  int pwmValue = map(ledValue, 0, 100, 0, 255);
  analogWrite(LED_PIN, pwmValue);
}

int ldrGetValue() 
{
  int raw = analogRead(LDR_PIN);
  // Normaliza a leitura do LDR de 0-4095 para 0-100
  return map(raw, 0, ldrMax, 0, 100);
}
```

## 1.4.3. Normalização de Dados

Para que o sistema seja compatível com diferentes resoluções de hardware, implementamos a seguinte normalização:

* **LDR:** A leitura analógica do ESP32 (12 bits: $0$ a $4095$) é mapeada para uma escala percentual de $0$ a $100$.
* **LED:** A intensidade informada pelo protocolo ($0-100$) é convertida para o ciclo de trabalho do PWM de 8 bits ($0-255$).

## 1.4.4. Resultados e Validação

Através do Monitor Serial, validamos o envio automático da mensagem `RES GET_LDR Z` a cada 2 segundos e a resposta imediata aos comandos enviados manualmente.

> **[Print do Monitor Serial]**

## 1.4.5. Dificuldades e Soluções

* **Lógica de Conflito:** Identificamos que a lógica de ativação automática sobrescreve comandos manuais após o ciclo de 2 segundos.
* *Entendimento:* Essa é a funcionalidade esperada para garantir que o limiar definido pelo usuário no `thresholdValue` seja respeitado autonomamente pelo sistema.


* **Manipulação de Strings:** Necessidade de separar o comando do valor numérico (parâmetro).
* *Solução:* Uso das funções `substring()` e `toInt()` para tratar as entradas da Serial.



## 1.4.6. Contribuições

* **João Pedro Cantuária:** Estruturação do firmware final, otimização das funções de normalização e documentação técnica.

---
