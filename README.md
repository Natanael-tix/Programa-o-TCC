# Programa-o-TCC
#include <Joystick.h>

// --- CONFIGURAÇÕES ---

const int potAcelerador = A0;     // Pino do acelerador
const int potFreio = A1;          // Pino do freio
const int potEmbreagem = A2;      // Pino da embreagem

const int encoderA = 8;           // Pino A do encoder
const int encoderB = 9;           // Pino B do encoder

const int botoes[] = {2, 3, 4, 5, 6, 7};   // Botões para o câmbio ou outros controles
const int numBotoes = 6;                   // Número de botões

// --- VARIÁVEIS GLOBAIS ---

volatile long posicaoVolante = 0;   // Posição do volante
int estadoAnteriorA = LOW;          // Estado anterior do encoder

// --- CRIAÇÃO DO JOYSTICK ---
Joystick_ Joystick(
    JOYSTICK_DEFAULT_REPORT_ID,
    JOYSTICK_TYPE_JOYSTICK,
    numBotoes,      // Quantidade de botões
    0,              // Hat switches
    true, true, true,   // Eixos X, Y, Z habilitados
    false, false, false,
    false, false, false
);

// --- CONFIGURAÇÃO INICIAL ---

void setup() {

    // Inicializa os botões com pull-up
    for (int i = 0; i < numBotoes; i++) {
        pinMode(botoes[i], INPUT_PULLUP);
    }

    // Inicializa os pinos do encoder
    pinMode(encoderA, INPUT_PULLUP);
    pinMode(encoderB, INPUT_PULLUP);
    attachInterrupt(digitalPinToInterrupt(encoderA), leituraEncoder, CHANGE);

    // Inicializa os potenciômetros (pedais)
    pinMode(potAcelerador, INPUT);
    pinMode(potFreio, INPUT);
    pinMode(potEmbreagem, INPUT);

    // Inicializa o Joystick
    Joystick.begin();
}

void loop() {
    // --- LEITURA DA POSIÇÃO DO VOLANTE ---
    long pos;

    noInterrupts();        // Desativa interrupções para ler com segurança
    pos = posicaoVolante;
    interrupts();          // Reativa interrupções

    // Mapeia a posição do volante para o intervalo de 0–1023
    long eixoX = map(pos, -500, 500, 0, 1023);
    eixoX = constrain(eixoX, 0, 1023); // Garante intervalo válido
    Joystick.setXAxis(eixoX);          // Atualiza eixo X (volante)

    // --- LEITURA DOS PEDAIS ---
    int acelerador = analogRead(potAcelerador); // Leitura do acelerador
    int freio      = analogRead(potFreio);      // Leitura do freio
    int embreagem  = analogRead(potEmbreagem);  // Leitura da embreagem

    Joystick.setYAxis(acelerador);   // Acelerador → eixo Y
    Joystick.setZAxis(freio);        // Freio → eixo Z
    // (embreagem pode ser mapeada depois se quiser)

    // --- LEITURA DOS BOTÕES (MARCHAS) ---
    for (int i = 0; i < numBotoes; i++) {
        bool pressed = !digitalRead(botoes[i]);  // Botão pressionado = LOW
        Joystick.setButton(i, pressed);
    }

    // Delay para estabilidade do loop
    delay(5);
}

// --- FUNÇÃO DE INTERRUPÇÃO PARA LEITURA DO ENCODER ---
void leituraEncoder() {

    int estadoA = digitalRead(encoderA); // Lê o pino A do encoder
    int estadoB = digitalRead(encoderB); // Lê o pino B do encoder

    // Se o estado de A mudou, atualiza a posição do volante
    if (estadoA != estadoAnteriorA) {

        if (estadoB != estadoA) {
            posicaoVolante++;    // Volante gira no sentido horário
        } else {
            posicaoVolante--;    // Volante gira no sentido anti-horário
        }
    }

    estadoAnteriorA = estadoA;   // Atualiza estado anterior
}


  // --- LEITURA DOS PEDAIS ---
  int acelerador = analogRead(potAcelerador); // Leitura do acelerador
  int freio      = analogRead(potFreio);      // Leitura do freio
  int embreagem  = analogRead(potEmbreagem);  // Leitura da embreagem

  Joystick.setYAxis(acelerador); // Atualiza
