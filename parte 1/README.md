# Parte 01 - Programação Básica com Arduino

Este projeto representa uma introdução prática ao desenvolvimento com Arduino, implementando o clássico exemplo de piscar um LED, conhecido como "Blink". Trata-se de um exercício fundamental para quem está começando a trabalhar com microcontroladores e programação embarcada.

## Descrição do Projeto

O objetivo principal desta atividade é demonstrar os conceitos básicos de programação para Arduino, incluindo a configuração de pinos digitais e o controle de saídas. O programa desenvolvido faz com que o LED integrado na placa Arduino (LED_BUILTIN) alterne entre os estados ligado e desligado em intervalos regulares de meio segundo.

Este tipo de projeto serve como base para entender como funciona a comunicação entre software e hardware em sistemas embarcados, além de introduzir conceitos importantes como configuração inicial (setup) e loop de execução contínua.

## Funcionamento do Código

O código foi estruturado em duas funções principais, seguindo o padrão da arquitetura Arduino:

### Função setup()

A função `setup()` é executada uma única vez quando a placa é ligada ou resetada. Neste projeto, ela é responsável por configurar o pino do LED integrado como saída (OUTPUT), preparando o microcontrolador para enviar sinais elétricos que controlarão o estado do LED.

### Função loop()

A função `loop()` executa continuamente após o término da função `setup()`. Nela, implementamos a lógica principal do programa:

1. O LED é aceso através do comando `digitalWrite(LED_BUILTIN, HIGH)`, que envia um sinal alto (5V) para o pino
2. O programa aguarda 500 milissegundos com o LED aceso
3. O LED é apagado com `digitalWrite(LED_BUILTIN, LOW)`, enviando um sinal baixo (0V) para o pino
4. Novamente aguarda 500 milissegundos, agora com o LED apagado
5. O ciclo se repete indefinidamente

## Código Implementado

```cpp
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(500);
  digitalWrite(LED_BUILTIN, LOW);
  delay(500);
}
```

## Componentes Utilizados

- Placa Arduino (qualquer modelo com LED integrado)
- Cabo USB para conexão e alimentação
- Arduino IDE para upload do código

## Demonstração em Vídeo

[Vídeo demonstrativo](./video01.mp4)
