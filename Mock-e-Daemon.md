## 3.1 Driver Mock do SmartLamp Para Testes do Daemon

### Uma explicacao curta sobre por que o mock ajuda no desenvolvimento paralelo.
O mock (simulação) atua como um substituto temporário para o hardware real (ESP32) e para o driver USB definitivo. Em Engenharia de Software, isto permite o desacoplamento de tarefas. Na prática, significa que a equipa responsável por desenvolver o Daemon (a aplicação que corre em background no espaço do utilizador) pode começar a programar e a testar a lógica de leitura e escrita nos ficheiros do sysfs de imediato. Não é necessário esperar que o hardware físico esteja montado ou que o driver final esteja concluído, o que otimiza e acelera significativamente o tempo de desenvolvimento geral do projeto.

### Um print escrevendo um valor em /sys/kernel/smartlamp/ldr.
<img width="1117" height="49" alt="image" src="https://github.com/user-attachments/assets/f293c20e-7159-4f60-be2d-2236f1749185" />

### Um print lendo o mesmo valor de /sys/kernel/smartlamp/ldr.
<img width="984" height="54" alt="image" src="https://github.com/user-attachments/assets/63ac68b3-12c2-4e11-bfc6-9063969a9660" />

### Dificuldades encontradas.
Entender a lógica de interseção dos comandos do terminal. Foi necessário usar corretamente a função strcmp() para ler o attr_name e garantir que as funções attr_show (leitura via comando 'cat') e attr_store (escrita via 'echo') atualizavam as variáveis corretas (mock_led, mock_ldr, mock_threshold), respeitando os limites estabelecidos pela função clamp_percent.

### Contribuicoes de cada integrante.
Caio e André ficaram responsáveis pela atividade. Depois de um debate inicial, eles definiram a lógica de como executar a tarefa. Por fim, a equipe conseguiu chegar a uma solução para o problema apresetnado.

## 3.2: Daemon - Leitura do LDR e Mapeamento de Brilho

### Uma explicacao curta sobre o papel de um daemon.
Um daemon é um programa de computador que corre continuamente em segundo plano (background), sem a necessidade de interação direta do utilizador. Neste projeto, o seu papel é atuar como a inteligência do sistema: ele acorda periodicamente, lê os dados do sensor de luminosidade (LDR) através do sistema de ficheiros do kernel (sysfs), calcula o percentual de brilho ideal e garante que o ecrã nunca se apaga totalmente, preparando o valor para ser aplicado ao hardware.

### Um print do daemon lendo o LDR.
<img width="1649" height="906" alt="image" src="https://github.com/user-attachments/assets/4aa5e0d4-695f-405d-a87e-19a7169e9e28" />

### Um print alterando o LDR pelo mock e o daemon reagindo.
<img width="1853" height="879" alt="image" src="https://github.com/user-attachments/assets/413c5958-858c-4cb6-bca0-45f2a000dbc3" />

### Dificuldades encontradas.
Durante os testes iniciais, deparámo-nos com a mensagem de erro failed to read /sys/kernel/smartlamp/ldr. Compreendemos que isto ocorreu porque tentámos executar o daemon antes de carregar o módulo mock no kernel. Isto reforçou a importância da ordem de execução: o sistema de ficheiros virtual (sysfs) precisa de ser criado pelo driver (usando sudo insmod test_driver.ko) antes que o daemon possa aceder ao caminho /sys/kernel/smartlamp/ldr. Além disso, validar a lógica matemática de limite inferior (brilho mínimo de 10%) exigiu atenção na implementação da função ldr_to_percent.

### Contribuicoes de cada integrante.
Ambos o Caio e André trabalharam primeiro no entendimento do problema, depois nas ideias da solução e, por fim, a execução.


