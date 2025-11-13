# Arduino
Projeto em grupo desenvolvido em sala de aula que utiliza um Arduino para transmitir mensagens em código Morse por meio de um LED. O programa converte texto em sinais luminosos de pontos e traços, representando letras e números. Atividade prática para aplicar lógica de programação e eletrônica básica.
# 💡 Código Morse com Arduino

Projeto em grupo desenvolvido em sala de aula que utiliza um **Arduino** para transmitir mensagens em **código Morse** através de um **LED**.  
O programa converte o texto em sinais luminosos de **pontos (.)** e **traços (-)**, representando letras e números conforme o alfabeto Morse.

💡 Atividade prática para aplicar conceitos de **lógica de programação** e **eletrônica básica**.

## ⚙️ Componentes Utilizados
- 1x Arduino Uno  
- 1x LED  
- 1x Resistor (220Ω)  
- Jumpers e protoboard  

## 🧠 Funcionamento
- Cada letra é convertida em seu equivalente Morse.  
- O LED pisca curto para “.” e longo para “-”.  
- Espaços entre letras e palavras seguem os tempos padrão do código Morse.  

## 🚀 Execução
1. Copie o código para o **Arduino IDE**.  
2. Conecte o LED ao pino **13** e ao **GND** (com resistor).  
3. Envie o código para a placa.  
4. Observe a mensagem piscando em código Morse!  

---

👩‍💻 **Atividade em grupo desenvolvida em sala de aula – Programação e Eletrônica.**

int led = 13;

int dotTime = 200;



void setup() {

 pinMode(led, OUTPUT);

}



void loop() {

 String message = "HELLO WORLD";

 message.toUpperCase();

 for (int i = 0; i < message.length(); i++) {

  char c = message[i];

  if (c == ' ') {

   delay(dotTime * 7);

  } else {

   sendMorse(c);

   delay(dotTime * 3);

  }

 }

 delay(5000);

}



void sendMorse(char letter) {

 String morse = "";

 switch (letter) {

  case 'A': morse = ".-"; break;

  case 'B': morse = "-..."; break;

  case 'C': morse = "-.-."; break;

  case 'D': morse = "-.."; break;

  case 'E': morse = "."; break;

  case 'F': morse = "..-."; break;

  case 'G': morse = "--."; break;

  case 'H': morse = "...."; break;

  case 'I': morse = ".."; break;

  case 'J': morse = ".---"; break;

  case 'K': morse = "-.-"; break;

  case 'L': morse = ".-.."; break;

  case 'M': morse = "--"; break;

  case 'N': morse = "-."; break;

  case 'O': morse = "---"; break;

  case 'P': morse = ".--."; break;

  case 'Q': morse = "--.-"; break;

  case 'R': morse = ".-."; break;

  case 'S': morse = "..."; break;

  case 'T': morse = "-"; break;

  case 'U': morse = "..-"; break;

  case 'V': morse = "...-"; break;

  case 'W': morse = ".--"; break;

  case 'X': morse = "-..-"; break;

  case 'Y': morse = "-.--"; break;

  case 'Z': morse = "--.."; break;

  case '1': morse = ".----"; break;

  case '2': morse = "..---"; break;

  case '3': morse = "...--"; break;

  case '4': morse = "....-"; break;

  case '5': morse = "....."; break;

  case '6': morse = "-...."; break;

  case '7': morse = "--..."; break;

  case '8': morse = "---.."; break;

  case '9': morse = "----."; break;

  case '0': morse = "-----"; break;

 }

 for (int i = 0; i < morse.length(); i++) {

  if (morse[i] == '.') blinkDot();

  else if (morse[i] == '-') blinkDash();

  delay(dotTime);

 }

}



void blinkDot() {

 digitalWrite(led, HIGH);

 delay(dotTime);

 digitalWrite(led, LOW);

}



void blinkDash() {

 digitalWrite(led, HIGH);

 delay(dotTime * 3);

 digitalWrite(led, LOW);

}
