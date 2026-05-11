Welcome to the Hands-On-Linux wiki!

### Uma explicacao curta sobre por que o mock ajuda no desenvolvimento paralelo.
O mock (simulação) atua como um substituto temporário para o hardware real (ESP32) e para o driver USB definitivo. Em Engenharia de Software, isto permite o desacoplamento de tarefas. Na prática, significa que a equipa responsável por desenvolver o Daemon (a aplicação que corre em background no espaço do utilizador) pode começar a programar e a testar a lógica de leitura e escrita nos ficheiros do sysfs de imediato. Não é necessário esperar que o hardware físico esteja montado ou que o driver final esteja concluído, o que otimiza e acelera significativamente o tempo de desenvolvimento geral do projeto.

### Um print escrevendo um valor em /sys/kernel/smartlamp/ldr.
<img width="1117" height="49" alt="image" src="https://github.com/user-attachments/assets/f293c20e-7159-4f60-be2d-2236f1749185" />

### Um print lendo o mesmo valor de /sys/kernel/smartlamp/ldr.
<img width="984" height="54" alt="image" src="https://github.com/user-attachments/assets/63ac68b3-12c2-4e11-bfc6-9063969a9660" />

### Dificuldades encontradas.
Entender a lógica de interceção dos comandos do terminal. Foi necessário usar corretamente a função strcmp() para ler o attr_name e garantir que as funções attr_show (leitura via cat) e attr_store (escrita via echo) atualizavam as variáveis corretas (mock_led, mock_ldr, mock_threshold), respeitando os limites estabelecidos pela função clamp_percent.

### Contribuicoes de cada integrante.
Caio e André ficaram responsáveis pela atividade e ,depois de conversarem e pensarem sobre a lógica para fazer a task, conseguiram chegar a uma solução para o problema, com ajuda de toda a equipe também.
