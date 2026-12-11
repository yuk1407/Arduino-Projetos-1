# Arduino-Projetos-1

## Posso andar?

## Descrição

Melhoria do semáforo acessível, que regula o volume do sinal sonoro de acordo com o ruído do ambiente. Dessa forma, em locais mais barulhentos, pessoas com deficiência visual podem se orientar e atravessar a via com mais segurança. Além disso, a tecnologia contribui para a redução da poluição sonora.
## Circuito do projeto

![Esquemático do circuito](Circuito.png)

## Componentes

| Componente | Quantidade | Observação |
|---|---|---|
| Arduino (Uno ou compatível) | 1 | |
| LEDs (vermelho, amarelo e verde) | 3 | Pinos 8, 9 e 11 |
| Resistores para os LEDs | 3 | 220 Ω |
| Sensor de som | 1 | Saída no pino A1 |
| Módulo MP3 YX5300 | 1 | Pinos 6 e 7 |
| Cartão microSD | 1 | Com o arquivo de som |
| Alto-falante com entrada P2 | 1 | |
| Protoboard e jumpers | — | |

## Funcionalidades

- Controle de um semáforo com LEDs (pinos digitais 8, 9 e 11).
- Leitura do sensor de som no pino analógico A1.
- Medição da amplitude do som (máximo − mínimo) em janelas de 50 ms.
- Sensor ativo apenas durante o estado verde do semáforo.
- Registro do menor e do maior som captados, reiniciados toda vez que o semáforo volta ao verde.
- Cálculo do volume (0 a 30) a partir da média entre o menor e o maior som captados.
- Reprodução de áudio pelo módulo MP3 YX5300.

## Membros do grupo:
- André Allysson Lira Barros
- Felipe Nunes Leal
- Guilherme Motta de Almeida Gouveia
- João Vinicius Mendonça De Siqueira
- Maria Clara Freitas de Barros Correia
- Mateus Luiz da Luz Freitas
- Steven Kang Lin
- Maria Augusta Alcântara Cardoso dos Santos
- Lucas Rodrigues Regis
- Roberta Cristiny de Sousa Silva
