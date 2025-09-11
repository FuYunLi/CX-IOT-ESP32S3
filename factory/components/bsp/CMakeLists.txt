idf_component_register(SRCS "lcd/st7789_i80.c" "lcd/ft6336u_driver.c" "xl9555/xl9555.c" "light/light.c" "light/led_ws2812.c"
                    INCLUDE_DIRS "lcd" "xl9555" "light"
                    REQUIRES    esp_lcd esp_driver_rmt esp_driver_ledc)
