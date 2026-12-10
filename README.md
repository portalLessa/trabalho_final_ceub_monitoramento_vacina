# Sistema de Monitoramento e Controle de Armazenamento de Vacinas

Sistema embarcado que monitora as condições de uma câmara simulada de armazenamento de vacinas. Ele usa um microcontrolador **MSP430F5529** para medir temperatura, umidade e luminosidade, controlar a ventilação de acordo com a temperatura e emitir alertas visuais e sonoros.

## Funcionalidades

- Medição de **temperatura** com o sensor LM35, com média móvel para suavizar as leituras.
- Medição de **umidade relativa** com o sensor DHT11.
- Medição de **luminosidade** com um LDR.
- **Controle da ventoinha** por PWM, com velocidade ajustada conforme a temperatura.
- **LEDs de alerta** para temperatura, umidade e luminosidade fora da faixa.
- **Buzzer** que dispara quando a temperatura ou a luminosidade ficam fora da faixa por mais de 5 segundos.
- **Display LCD 16x2** com telas alternadas por um botão.

## Componentes

| Componente | Função |
|---|---|
| MSP430F5529 LaunchPad | Microcontrolador principal |
| LM35 | Sensor de temperatura |
| DHT11 | Sensor de umidade |
| LDR + resistor de 10 kΩ | Sensor de luminosidade |
| Ventoinha 12 V + ponte H L298N | Ventilação da câmara |
| LCD 16x2 com módulo I²C | Exibição das medidas |
| Botão | Troca de telas do LCD |
| Buzzer 5 V | Alerta sonoro |
| 3 LEDs | Alertas visuais |

## Estrutura do código

```text
codigo/
├── app/     # Lógica da aplicação (telas do LCD e alarmes dos LEDs)
├── src/     # Drivers dos periféricos (ADC, DHT11, PWM, LCD, botão, buzzer)
├── utils/   # Funções auxiliares
└── main.c   # Inicialização e laço principal
```

## Funcionamento

O programa roda em um laço principal a cada 50 ms:

1. Lê a temperatura (LM35) e calcula a média.
2. A cada 1 segundo, lê a luminosidade (LDR) e a umidade (DHT11).
3. Ajusta a ventoinha, os LEDs e o buzzer de acordo com as leituras.
4. Atualiza o display conforme a tela selecionada pelo botão.

Nos primeiros 5 segundos após ligar, a ventoinha e os alarmes de temperatura ficam desativados para que a média das leituras se estabilize.

## Como executar

1. Monte o circuito com os componentes listados acima.
2. Abra o projeto no **Code Composer Studio** com suporte ao MSP430.
3. Conecte o MSP430F5529 LaunchPad, compile e grave o programa.

## Observação

Este é um protótipo acadêmico de bancada e não foi validado para o armazenamento real de vacinas.

## Autores

- **Henrique Portal Lessa** – RA: 22402204
- **Daniel Costa Góis** – RA: 22607669

---

Trabalho final desenvolvido no **CEUB** (Centro Universitário de Brasília).
