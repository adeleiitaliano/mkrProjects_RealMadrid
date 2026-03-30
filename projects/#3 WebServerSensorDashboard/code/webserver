#include <WiFiNINA.h>
#include <ArduinoHttpClient.h>
#include <Arduino_MKRIoTCarrier.h>

char ssid[] = "TP-LINK_847074";
char password[] = "24703567";

char server[] = "api.thingspeak.com";
String apiKey = "JFGAU19JXTUKSPY4";

WiFiClient wifi;
HttpClient client = HttpClient(wifi, server, 80);
MKRIoTCarrier carrier;

void setup() {
  Serial.begin(115200);
  while (!Serial); 

  if (!carrier.begin()) {
    Serial.println("Errore nell'inizializzazione del MKR IoT Carrier!");
    while (1);
  }


  carrier.Env.begin();

  // Connessione Wi-Fi
  Serial.print("Connessione a ");
  Serial.println(ssid);

  while (WiFi.begin(ssid, password) != WL_CONNECTED) {
    Serial.print(".");
    delay(1000);
  }

  Serial.println("\nConnesso al Wi-Fi!");
}

void loop() {

  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("Wi-Fi disconnesso, riconnessione...");
    while (WiFi.begin(ssid, password) != WL_CONNECTED) {
      Serial.print(".");
      delay(1000);
    }
    Serial.println("\nRiconnesso!");
  }

  float temperatura = carrier.Env.readTemperature();
  float umidita = carrier.Env.readHumidity();
  float pressione = carrier.Pressure.readPressure() * 10;

  Serial.print("Temperatura: ");
  Serial.print(temperatura);
  Serial.println(" C");

  Serial.print("Umidita: ");
  Serial.print(umidita);
  Serial.println(" %");

  Serial.print("Pressione: ");
  Serial.print(pressione);
  Serial.println(" mBar");

  String url = "/update?api_key=" + apiKey + "&field1=" + String(temperatura) + "&field2=" + String(umidita) + "&field3=" + String(pressione) ;
  Serial.println("Invio dati a ThingSpeak...");

  client.get(url);

  int statusCode = client.responseStatusCode();
  String risposta = client.responseBody();

  Serial.print("Status HTTP: ");
  Serial.println(statusCode);
  Serial.println("Risposta del server: " + risposta);

  delay(15000); 
}
