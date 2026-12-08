
#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>
#include <ESP8266HTTPUpdateServer.h>
#include <WiFiManager.h>

ESP8266WebServer server(80);
ESP8266HTTPUpdateServer httpUpdater;

String responseData = "Waiting for inverter...";
String hexData = "No data yet";

unsigned long lastPoll = 0;

uint16_t crc16(const uint8_t *data, int len) {
  uint16_t crc = 0;

  for (int i = 0; i < len; i++) {
    crc ^= ((uint16_t)data[i] << 8);

    for (int j = 0; j < 8; j++) {
      if (crc & 0x8000)
        crc = (crc << 1) ^ 0x1021;
      else
        crc <<= 1;
    }
  }
  return crc;
}

void sendQPIGS() {
  const char command[] = "(QPIGS";
  uint16_t crc = crc16((const uint8_t*)command, 6);

  Serial.write((const uint8_t*)command, 6);
  Serial.write((uint8_t)(crc & 0xFF));
  Serial.write((uint8_t)(crc >> 8));
  Serial.write('\r');
  Serial.flush();
}

void readInverter() {
  String raw = "";
  String hex = "";
  unsigned long start = millis();

  while (millis() - start < 700) {
    while (Serial.available()) {
      uint8_t b = Serial.read();

      if (b >= 32 && b <= 126)
        raw += (char)b;

      char temp[4];
      sprintf(temp, "%02X ", b);
      hex += temp;
    }
    yield();
  }

  if (raw.length() > 0) {
    responseData = raw;
    hexData = hex;
  } else {
    responseData = "NO DATA";
    hexData = "No response received";
  }
}

void handleRoot() {
  String page = "<html><head>";
  page += "<meta name='viewport' content='width=device-width'>";
  page += "<meta http-equiv='refresh' content='3'>";
  page += "</head><body style='font-family:Arial;font-size:18px'>";
  page += "<h2>Ziewnic Inverter Monitor</h2>";
  page += "<b>Command:</b> QPIGS<br><br>";
  page += "<b>Response:</b><br><pre>";
  page += responseData;
  page += "</pre><br><b>HEX Data:</b><br><pre>";
  page += hexData;
  page += "</pre><br><a href='/update'>Firmware Update</a>";
  page += "</body></html>";

  server.send(200, "text/html", page);
}

void setup() {
  Serial.begin(2400, SERIAL_8N1);

  WiFiManager wm;
  wm.setConfigPortalTimeout(180);

  bool connected = wm.autoConnect("Ziewnic_Inverter_Setup");

  if (!connected) {
    ESP.restart();
  }

  server.on("/", handleRoot);

  httpUpdater.setup(&server, "/update", "admin", "12345678");

  server.begin();
}

void loop() {
  server.handleClient();

  if (millis() - lastPoll >= 2000) {
    lastPoll = millis();
    sendQPIGS();
    readInverter();
  }
}
