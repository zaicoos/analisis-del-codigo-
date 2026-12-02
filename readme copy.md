Actividad 1. Reconocer las instrucciones*

1. const int LED_VERDE = 10; indica que el LED verde está conectado al pin 10.

2. pinMode(LED_ROJO, OUTPUT); configura el pin rojo como una salida.

3. digitalWrite(LED_VERDE, HIGH); sirve para encender el LED verde.

4. digitalWrite(LED_VERDE, LOW); sirve para apagar el LED verde.

5. delay(2000); hace que Arduino espere 2 segundos.

6. loop() se ejecuta una sola vez o se repite continuamente: se repite continuamente.

Actividad 2. Interpretar el código

a. Se enciende el LED conectado al pin 10.

b. Se apaga el LED conectado al pin 11.

c. Arduino espera 2 segundos (2000 milisegundos).

d. Si cambiamos HIGH por LOW en la primera instrucción, el pin 10 se apaga en lugar de encenderse.

Actividad 3. Predecir el resultado
 a. Solo el verde.

Explicación: el pin 10 se enciende y luego se apaga; el pin 11 también queda apagado y el pin 12 se enciende. Suponiendo que el pin 12 corresponde al LED verde, queda encendido solo el verde.

Actividad 4. Modificar los tiempos

a. Verde: delay(5000);

b. Amarillo: delay(2000);

c. Rojo: delay(4000);

Actividad 5. Completar el código

cpp
void setup() {
  pinMode(11, OUTPUT);
}
void loop() {
  digitalWrite(11, HIGH);
  delay(2000);
  digitalWrite(11, LOW);
  delay(1000);
}
OUTPUT: configura el pin como salida.

HIGH: enciende el LED.

2000: espera 2 segundos.

LOW: apaga el LED.

1000: espera 1 segundo antes de repetir el ciclo.



