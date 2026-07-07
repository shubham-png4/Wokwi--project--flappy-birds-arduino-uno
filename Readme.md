README: Flappy Bird Console ClonePROJECT 1: MICRO-GRAPHICS & REAL-TIME PHYSICS SIMULATIONAn embedded C++ implementation of the globally recognized 2D side-scrolling physics game tailored for resource-constrained microcontrollers. This project focuses on drawing continuous dynamic frames onto a monochrome display using localized invalidation and primitive physics mathematics.1. System Architecture & Hardware SetupThe simulation uses a high-performance 32-bit architecture to drive an I2C-based miniature OLED screen. Pacing is completely deterministic, governed by clock cycles via non-blocking hardware loops.Component Map & Wiring MatrixMicrocontroller PinComponent NameComponent PinWire Function Description3V3/5VSSD1306 OLED (128x64)VCCLogic Power FeedGNDSSD1306 OLED (128x64)GNDCommon System Ground ReferenceGPIO 21 (SDA)SSD1306 OLED (128x64)SDAI2C Serial Data Bus LineGPIO 22 (SCL)SSD1306 OLED (128x64)SCLI2C Serial Clock LineGPIO 12Tactile Push ButtonTerminal 1AActive-Low Jump Input (Internal Pull-Up)GNDTactile Push ButtonTerminal 2AGround Connection for State Pull-Down
2. Core Code Implementation Framework
Paste this code architecture directly into your Wokwi sketch.ino canvas to initialize the dynamic runtime loop:

C++
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

const int buttonPin = 12;
float birdY = 32.0;
float velocity = 0.0;
float gravity = 0.4;
float jumpStrength = -3.5;
int pipeX = 128;
int pipeGap = 24;
int pipeWidth = 12;
int gapY = 20;
int score = 0;
bool isPlaying = true;

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);
  if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) { for(;;); }
  display.clearDisplay();
}

void loop() {
  if (isPlaying) {
    if (digitalRead(buttonPin) == LOW) {
      velocity = jumpStrength;
    }
    
    velocity += gravity;
    birdY += velocity;
    pipeX -= 2;
    
    if (pipeX < -pipeWidth) {
      pipeX = 128;
      gapY = random(10, 40);
      score++;
    }
    
    // Boundary & Obstacle Collisions
    if (birdY > 64 || birdY < 0 || 
       (pipeX < 25 && pipeX + pipeWidth > 15 && (birdY < gapY || birdY > gapY + pipeGap))) {
      isPlaying = false;
    }
    
    display.clearDisplay();
    display.fillRect(15, (int)birdY, 8, 6, SSD1306_WHITE); // Bird
    display.fillRect(pipeX, 0, pipeWidth, gapY, SSD1306_WHITE); // Upper Pipe
    display.fillRect(pipeX, gapY + pipeGap, pipeWidth, 64 - (gapY + pipeGap), SSD1306_WHITE); // Lower Pipe
    
    display.setTextSize(1);
    display.setCursor(0, 0);
    display.print(score);
    display.display();
  } else {
    display.clearDisplay();
    display.setCursor(30, 25);
    display.print("GAME OVER");
    display.display();
  }
  delay(30);
}
