#include <Arduino.h>
#include <freertos/FreeRTOS.h>
#include <freertos/task.h>


// Declaración de la función de la tarea antes de usarla
void anotherTask(void * parameter);


void setup() {
  // Inicializamos el puerto serie a 115200 baudios
  Serial.begin(115200);


  /* we create a new task here */
  xTaskCreate(
    anotherTask,      /* Task function. */
    "another Task",   /* name of task. */
    10000,            /* Stack size of task */
    NULL,             /* parameter of the task */
    1,                /* priority of the task */
    NULL              /* Task handle to keep track of created task */
  );
}


/* the forever loop() function is invoked by Arduino ESP32 loopTask */
void loop() {
  Serial.println("this is ESP32 Task");
  delay(1000);
}


/* this function will be invoked when additionalTask was created */
void anotherTask(void * parameter) {
  /* loop forever */
  for(;;) {
    Serial.println("this is another Task");
    delay(1000);
  }
 
  /* delete a task when finish,
     this will never happen because this is infinity loop */
  vTaskDelete(NULL);
}
