#include <PS2X_lib.h>  // para v1.6

PS2X ps2x; // cria a classe do controle PS2

// atualmente a biblioteca NÃO suporta controle plug and play (hot plug),
// ou seja, você deve reiniciar o Arduino após conectar o controle,
// ou chamar config_gamepad(pinos) novamente após conectar o controle.
int error = 0; 
byte type = 0;
byte vibrate = 0;

void setup() {
  Serial.begin(115200);

  error = ps2x.config_gamepad(8, 12, A0, 13, true, true); 
  // configura os pinos e opções:
  // GamePad(clock, command, attention, data, pressão?, vibração?)

  if (error == 0) {
    Serial.println("Controle encontrado, configuração realizada com sucesso");
    Serial.println("Teste todos os botões, o X fará o controle vibrar;");
    Serial.println("quanto mais pressionar, mais rápido ele vibra;");
    Serial.println("segurar R1 mostra valores dos analógicos;");
  }

  else if (error == 1)
    Serial.println("Controle não encontrado, verifique a fiação.");

  else if (error == 2)
    Serial.println("Controle encontrado, mas não aceita comandos.");

  else if (error == 3)
    Serial.println("Controle recusou modo de pressão (pode não suportar).");

  type = ps2x.readType();

  switch (type) {
    case 0:
      Serial.println("Tipo de controle desconhecido");
      break;

    case 1:
      Serial.println("Controle DualShock encontrado");
      break;
  }
}

void loop() {

  // Você deve ler o controle para obter novos valores
  // ps2x.read_gamepad(vibração pequena, vibração grande 0-255)
  // se não quiser vibração use ps2x.read_gamepad();

  if (error == 1) // pula loop se não houver controle
    return;

    // Controle DualShock

    ps2x.read_gamepad(false, vibrate);

    if (ps2x.Button(PSB_START))
      Serial.println("Start pressionado");

    if (ps2x.Button(PSB_SELECT))
      Serial.println("Select pressionado");

    if (ps2x.Button(PSB_PAD_UP)) {
      Serial.print("Cima ");
      Serial.println(ps2x.Analog(PSAB_PAD_UP));
    }

    if (ps2x.Button(PSB_PAD_RIGHT)) {
      Serial.print("Direita ");
      Serial.println(ps2x.Analog(PSAB_PAD_RIGHT));
    }

    if (ps2x.Button(PSB_PAD_LEFT)) {
      Serial.print("Esquerda ");
      Serial.println(ps2x.Analog(PSAB_PAD_LEFT));
    }

    if (ps2x.Button(PSB_PAD_DOWN)) {
      Serial.print("Baixo ");
      Serial.println(ps2x.Analog(PSAB_PAD_DOWN));
    }

    vibrate = ps2x.Analog(PSAB_BLUE);

    if (ps2x.NewButtonState()) {

      if (ps2x.Button(PSB_L3))
        Serial.println("L3 pressionado");

      if (ps2x.Button(PSB_R3))
        Serial.println("R3 pressionado");

      if (ps2x.Button(PSB_L1))
        Serial.println("L1 pressionado");
      
      if (ps2x.Button(PSB_L2))
        Serial.println("L2 pressionado");
      
      if (ps2x.Button(PSB_R2))
        Serial.println("R2 pressionado");

      if (ps2x.Button(PSB_GREEN))
        Serial.println("Triângulo pressionado");
    }

    if (ps2x.ButtonPressed(PSB_RED))
      Serial.println("Circulo pressionado");

    if (ps2x.ButtonReleased(PSB_PINK))
      Serial.println("Quadrado precionado");

    if (ps2x.NewButtonState(PSB_BLUE))
      Serial.println("Botão X precionado");

    if (ps2x.Button(PSB_R1)) {
      Serial.print("Analógicos: ");
      Serial.print(ps2x.Analog(PSS_LY));
      Serial.print(",");
      Serial.print(ps2x.Analog(PSS_LX));
      Serial.print(",");
      Serial.print(ps2x.Analog(PSS_RY));
      Serial.print(",");
      Serial.println(ps2x.Analog(PSS_RX));
    }

  delay(50);
}
