Solmáforo — Painel Informativo de Radiação Ultravioleta (UV)

​Protótipo de painel e semáforo informativo de radiação ultravioleta (UV) solar em tempo real, desenvolvido como Trabalho de Conclusão de Curso (TCC) e apresentado na Jornacitec no curso de Tecnologia em Análise e Desenvolvimento de Sistemas (ADS) — Fatec Botucatu (Centro Paula Souza).

​Autoria e orientação
​Ana Eloise Franco Nuñez Barduco — Graduanda em ADS, Fatec Botucatu
​Davi Rodrigo de Miranda — Mestrando em Engenharia Agrícola, FCA/UNESP Botucatu
​Ricardo Rall — Doutor em Agronomia e Docente, Fatec Botucatu

​Objetivo
​Monitorar continuamente a intensidade da radiação ultravioleta solar no ambiente, calcular o Índice UV, exibir o valor em um display gráfico e acionar faixas luminosas de alerta (lógica de semáforo/sinalização) para orientar a população sobre medidas de fotoproteção.

​Arquitetura do sistema
​O protótipo integra leitura analógica, processamento embarcado, sinalização por faixas de cores e exibição numérica:
​1. Aquisição do sinal: o sensor UVM-30A envia leitura analógica proporcional à radiação UV para a entrada A0 do Arduino Uno, sendo convertida para tensão em milivolts (mV).
​2. Classificação do Índice UV: a função Calcula_nivel_UV() compara a tensão obtida com as faixas do Índice UV (0 a 11+), atualizando a variável UV_index.
​3. Sinalização de semáforo (relés e LEDs): módulos de relés (rele1 a rele5) controlam o acionamento das fitas/barras de LED correspondentes a cada nível de exposição.
​4. Exibição gráfica: a biblioteca U8glib (u8g) renderiza o layout "Medidor UV", o selo "INDEX" e o valor numérico centralizado (posicao ajustada conforme a quantidade de dígitos).

​Hardware e componentes
​Microcontrolador: Arduino Uno
​Sensor UV: UVM-30A (saída analógica em A0)
​Display: Display gráfico I2C 128×64 compatível com U8glib (SSD1306 / SH1106)
​Acionamento: Módulo de 4 relés + módulo de 1 relé (5 canais: rele1 a rele5 nos pinos digitais 2 a 6)
​Sinalização visual: Barras/fitas de LED para representação das faixas de risco UV
​Alimentação: Fonte externa conectada ao Arduino Uno e ao barramento de potência
​Prototipagem elétrica: Fritzing
​Software e dependências
​Arduino IDE
​Biblioteca: U8glib (instalável pelo Gerenciador de Bibliotecas da Arduino IDE)
​Taxa serial: 9600 bps
​Estrutura do repositório
