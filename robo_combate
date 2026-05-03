#include <PS2X_lib.h>

PS2X ps2x;

byte vibrate = 0;

// =========================
// PINOS
// =========================
int IN1 = 9;
int IN2 = 6;
int IN3 = 5;
int IN4 = 3;

int MOTOR_CERRA = 7;
int MOTOR_2 = 8;

// =========================
// CONTROLE
// =========================
int velMax = 150;

// suavização (resposta)
int passo = 30;

// =========================
// MOTORES DAS RODAS
// =========================
void setMotor(int inA, int inB, int velocidade) {
  velocidade = constrain(velocidade, -255, 255);

  if (velocidade > 0) {
    analogWrite(inA, velocidade);
    analogWrite(inB, 0);
  } 
  else if (velocidade < 0) {
    analogWrite(inA, 0);
    analogWrite(inB, -velocidade);
  } 
  else {
    analogWrite(inA, 0);
    analogWrite(inB, 0);
  }
}

void mover(int velEsq, int velDir) {
  setMotor(IN1, IN2, velEsq);
  setMotor(IN3, IN4, velDir);
}

// =========================
// SETUP
// =========================
void setup() {

  ps2x.config_gamepad(8, 12, A0, 13, true, true);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  pinMode(MOTOR_CERRA, OUTPUT);
  pinMode(MOTOR_2, OUTPUT);
}

// =========================
// LOOP
// =========================
void loop() {

  ps2x.read_gamepad(false, vibrate);

  // =========================
  // MODO TURBO (R1)
  // =========================
  if (ps2x.Button(PSB_R1)) {
    velMax = 255;
  } else {
    velMax = 150;
  }

  // =========================
  // MOTORES PARA ARMAS
  // =========================
  bool cerra = ps2x.Button(PSB_PAD_UP);
  bool m2    = ps2x.Button(PSB_CIRCLE);

  digitalWrite(MOTOR_CERRA, cerra);
  digitalWrite(MOTOR_2, m2);

  // =========================
  // INPUT
  // =========================
  bool frente = ps2x.Button(PSB_CROSS);
  bool tras   = ps2x.Button(PSB_SQUARE);
  bool esq    = ps2x.Button(PSB_PAD_LEFT);
  bool dir    = ps2x.Button(PSB_PAD_RIGHT);
  
  // =========================
  // CONTROLE TIPO TANQUE DE GUERRA
  // =========================
  int movimento = 0;   // avanço (frente/trás)
  int giro = 0;        // rotação (esquerda/direita)
  
  // frente / ré
  if (frente) movimento = velMax;
  else if (tras) movimento = -velMax;
  
  // giro (dinâmico)
  if (esq) giro = (movimento != 0) ? velMax * 0.7 : velMax;
  else if (dir) giro = (movimento != 0) ? -velMax * 0.7 : -velMax;
  
  // mistura diferencial (tanque)
  int alvoEsq = movimento - giro;
  int alvoDir = movimento + giro;
  
  // limite de velocidade
  alvoEsq = constrain(alvoEsq, -velMax, velMax);
  alvoDir = constrain(alvoDir, -velMax, velMax);

  // =========================
  // SISTEMA DE SUAVIZAÇÃO
  // =========================
  static int velEsqAtual = 0;
  static int velDirAtual = 0;

  if (velEsqAtual < alvoEsq) velEsqAtual += passo;
  if (velEsqAtual > alvoEsq) velEsqAtual -= passo;

  if (velDirAtual < alvoDir) velDirAtual += passo;
  if (velDirAtual > alvoDir) velDirAtual -= passo;

  velEsqAtual = constrain(velEsqAtual, -255, 255);
  velDirAtual = constrain(velDirAtual, -255, 255);

  // =========================
  // EXECUTA
  // =========================
  mover(velEsqAtual, velDirAtual);

  delay(30);
}
