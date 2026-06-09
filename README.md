# PM DataCenter Monitor IoT - Monitoramento Climático de Servidores

Este projeto consiste em um ecossistema de Internet das Coisas (IoT) voltado para monitorar continuamente as variáveis ambientais de um rack de servidores espaciais (Edge Computing) e o status dos seus sistemas de refrigeração e exaustão, gerando diagnósticos preventivos calculados diretamente no dispositivo.

---

## Tecnologias Utilizadas
* **Hardware:** ESP32, Sensor de Temperatura/Umidade DHT22, Módulo Display LCD 16x2 I2C, Buzzer (Exaustor), Push Buttons e LEDs.
* **Código-Fonte:** C++ (Framework Arduino)
* **Plataforma de Simulação:** [Wokwi](https://wokwi.com/)
* **Plataforma Cloud IoT:** [Thinger.io](https://thinger.io/)

---

## Como o Projeto Funciona (Lógica e Algoritmo)

O sistema opera através de um algoritmo de processamento local executado diretamente no ESP32. Para viabilizar testes rápidos de cenários críticos e apresentações em tempo real, as taxas de aquecimento e ganho de umidade foram intencionalmente aceleradas no simulador.

### 1. Controle de Ciclo e Captura de Dados
* **Monitoramento Ambiental:** A cada 2,5 segundos, o ESP32 realiza a leitura da temperatura e da umidade do rack de servidores através do sensor DHT22.
* **Simulação de Anomalias:** O sistema permite introduzir falhas físicas através de botões no circuito: o **Botão de Falha do Ar 1** (simula pane no climatizador principal, gerando ganho progressivo de temperatura) e o **Botão de Alta Umidade** (simula infiltração por condensação orbital, subindo a umidade).
* **Interface Local (Display):** O circuito conta com um botão físico de **Mudar Tela**, que altera em tempo real as informações exibidas no LCD entre a Tela 0 (Clima e Risco) e a Tela 1 (Status dos Climatizadores).
* **Interação Remota (Atuador):** Através do painel na nuvem, o usuário pode acionar um interruptor que activa o Exaustor mecânico (Buzzer) à distância a qualquer momento para forçar a circulação do ar.

### 2. Algoritmo de Cálculo de Risco (Processamento Local)
A cada leitura de 2,5 segundos, o ESP32 analisa os dados climáticos antigos e aplica limites técnicos reais de TI para determinar a estabilidade da infraestrutura e acionar as defesas automáticas:
* **Acionamento da Redundância (Ar 2):** Se a temperatura ultrapassar os 28.0°C ou a umidade passar de 60%, o ESP32 detecta o perigo e liga a unidade reserva (Ar 2). Uma vez acionado, o Ar 2 estabiliza a temperatura (travando o ganho em +0.0), provando a eficiência da contenção de danos.
* **Modo de Emergência:** Caso as variáveis continuem subindo devido a falhas extremas e atinjam marcas críticas (Temperatura acima de 35.0°C ou Umidade acima de 75%), o sistema força o Ar 2 em modo de emergência máxima e liga a exaustão forçada local.

### 3. Classificação e Diagnóstico
Com base na análise de criticidade calculada localmente, o ESP32 classifica o estado de funcionamento do Data Center em três níveis e chaveia os atuadores e alertas de segurança:
* **Risco BAIXO:** Status do Servidor ATIVO | Valida que o ambiente opera em condições ideais. Mantém o Ar 1 LIGADO, o Ar 2 DESLIGADO, ativa o LED Verde e desliga o sistema de exaustão/alarme.
* **Risco ALTO:** Status do Servidor ATENCAO | Disparado se a temperatura passar de 28.0°C ou umidade passar de 60%. O algoritmo ativa o Ar 2 para conter a crise, indica DEFEITO no Ar 1 (caso a falha esteja ativa) e aciona o LED Amarelo.
* **Risco CRITICO:** Status do Servidor PROTECAO | Cenário severo de superaquecimento (acima de 35.0°C) ou saturação de umidade (acima de 75%). Força o Ar 2 no máximo, ativa o LED Vermelho e liga o Exaustor/Buzzer local imediatamente para mitigar danos físicos ao hardware.

---

## Integração com a Nuvem (Thinger.io)

A cada 3 segundos de forma assíncrona, o ESP32 transmite as telemetrias para o painel do Thinger.io utilizando a tecnologia *Stream by Device*, atualizando os widgets através de recursos dedicados e independentes:

1. `temperatura` (Gauge) - Temperatura atualizada do rack em tempo real (°C).
2. `umidade` (Gauge) - Umidade relativa do ar simulada (%).
3. `risco` (Text) - Classificação atual do nível de risco ("BAIXO", "ALTO", "CRITICO").
4. `status_servidor` (Text) - Estado operacional geral da infraestrutura ("ATIVO", "ATENCAO", "PROTECAO").
5. `status_ar1` (Text) - Condição operacional do climatizador principal ("LIGADO" ou "DEFEITO").
6. `status_ar2` (Text) - Condição operacional da unidade de backup ("DESLIGADO", "LIGADO" ou "EMERGENCIA").
7. `status_exaustor` (Text) - Estado atual da exaustão mecânica ("LIGADO" ou "DESLIGADO").
8. `exaustor_remoto` (On/Off Switch) - Canal de controle de entrada para acionar e testar o exaustor (Buzzer) à distância.

---

## Como Executar e Testar 

1. Abra a simulação do circuito no Wokwi através do link público do projeto: **https://wokwi.com/projects/465289159835928577**
2. Clique no botão de **Play** para iniciar a execução e aguarde a inicialização do display LCD e a conexão Wi-Fi com a rede virtual `Wokwi-GUEST`.
3. **Teste do Painel:** Abra o seu Dashboard no Thinger.io para visualizar os medidores e blocos de texto sendo alimentados individualmente a cada 3 segundos.
4. **Simulação de Defeito Térmico:** Pressione o **Botão de Falha do Ar 1** no circuito do Wokwi. Observe a temperatura subir no gráfico. Ao passar de 28°C, o Ar 2 ligará automaticamente e travará o aquecimento estabilizando a linha do gráfico, mostrando a eficácia da redundância.
5. **Simulação de Defeito de Umidade:** Pressione o **Botão de Alta Umidade** no circuito do Wokwi. A umidade começará a subir de forma progressiva. Ao ultrapassar as marcas críticas configuradas, observe o painel na nuvem atualizar o nível de risco e disparar o sistema de exaustão mecânica de forma automatizada.
6. **Teste do Atuador Remoto:** No painel do Thinger.io, ligue o interruptor "Exaustor Remoto" e verifique o acionamento sonoro instantâneo de confirmação do Buzzer no simulador Wokwi.

---

## Vídeo Youtube
* **Link para o vídeo:** **https://youtu.be/3g4SkhVQWDg**

## Autoria e Identificação
* **Integrantes:**
	* Caio Kenzo Tayra - RM562979
	* Enzo Vieira Bernardini - RM563000
	* Nícolas Mota Cândido - RM561857
* **Turma:** [2TDSPI]
* **Instituição:** FIAP - 2026