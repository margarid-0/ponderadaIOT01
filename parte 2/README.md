# Parte 02 - Simulação Arduino no TinkerCad

Este projeto expande os conceitos introduzidos na primeira parte, agora utilizando a plataforma TinkerCad para simular um circuito Arduino com um LED externo. A simulação permite experimentar e validar o funcionamento do circuito antes de implementá-lo fisicamente, sendo uma ferramenta valiosa no processo de aprendizado e prototipagem.

## Descrição do Projeto

Diferentemente da primeira parte onde utilizamos o LED integrado da placa Arduino, neste projeto construímos um circuito virtual no TinkerCad conectando um LED externo ao pino digital 4 da placa. O objetivo é compreender não apenas a programação, mas também a montagem de circuitos básicos e a conexão de componentes externos.

A plataforma TinkerCad oferece um ambiente de simulação completo e interativo, permitindo visualizar o comportamento do circuito em tempo real sem a necessidade de componentes físicos. Isso facilita a experimentação e reduz o risco de danos aos componentes durante a fase de aprendizado.

## Funcionamento do Circuito

O circuito implementado consiste em um LED conectado ao pino digital 4 do Arduino, com um resistor em série para limitar a corrente e proteger tanto o LED quanto o microcontrolador. O código controla o estado deste LED, alternando entre ligado e desligado em intervalos de um segundo.

### Estrutura do Código

O programa segue a mesma arquitetura da primeira parte, porém com algumas diferenças importantes:

**Função setup()**

Configura o pino digital 4 como saída, estabelecendo que este pino será utilizado para enviar sinais ao LED. Esta configuração é essencial para que o Arduino saiba que irá controlar um componente conectado a este pino específico.

**Função loop()**

Implementa o ciclo de piscar do LED com os seguintes passos:

1. Ativa o pino 4 enviando um sinal alto (`digitalWrite(4, HIGH)`), acendendo o LED
2. Mantém o LED aceso por 1000 milissegundos (1 segundo)
3. Desativa o pino 4 enviando um sinal baixo (`digitalWrite(4, LOW)`), apagando o LED
4. Mantém o LED apagado por mais 1000 milissegundos
5. Retorna ao início do loop, repetindo o ciclo indefinidamente

## Código Implementado

```cpp
void setup()
{
  pinMode(4, OUTPUT);
}

void loop()
{
  digitalWrite(4, HIGH);
  delay(1000);
  digitalWrite(4, LOW);
  delay(1000);
}
```

## Acesso ao Projeto

O circuito completo pode ser visualizado, simulado e editado diretamente no TinkerCad através do link abaixo. Na plataforma, é possível iniciar a simulação, modificar componentes, ajustar valores e experimentar diferentes configurações.

[Acessar projeto no TinkerCad](https://www.tinkercad.com/things/jozBcG0f5X3-iot01?sharecode=Dnp93exDAdvuqaqKoAPEShsZTioI7Dwm90oJvu-06xI)

## Captura de Tela

Uma imagem do circuito montado no TinkerCad está disponível neste diretório para referência visual da montagem.

[Visualizar tela](./image.png)

## Diferenças em Relação à Parte 01

Enquanto a primeira parte utilizou o LED integrado na placa Arduino, este projeto trabalha com um componente externo conectado a um pino específico. Além disso, o intervalo de tempo foi ajustado para 1 segundo (1000ms) em vez de meio segundo, proporcionando um efeito visual mais lento e perceptível.

A escolha do pino 4 é arbitrária e poderia ser substituída por qualquer outro pino digital disponível no Arduino, desde que o código e a montagem física sejam atualizados de acordo.
