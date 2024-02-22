#include "DigiKeyboard.h"

void setup() {
  // Espera 5 segundos después de conectar el dispositivo
  DigiKeyboard.delay(5000);
}

void loop() {
  // Simula la pulsación de la tecla Windows o Comando
  DigiKeyboard.sendKeyStroke(0, MOD_GUI_LEFT);
  DigiKeyboard.delay(500);

  // Escribe y abre el navegador
  // Cambia 'chrome' por el nombre del navegador que prefieras, como 'firefox' o 'iexplore'
  DigiKeyboard.println("Opera Gx");
  DigiKeyboard.delay(2500);

  // Navega a una página web educativa
  DigiKeyboard.print("https://www.youtube.com/watch?v=BPsvAvGqeFQ");
  DigiKeyboard.sendKeyStroke(KEY_ENTER);
  DigiKeyboard.delay(5000);

  // Detiene la ejecución del script
  for (;;) {
    /* no hacer nada */
  }
}
