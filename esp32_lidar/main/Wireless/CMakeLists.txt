idf_component_register(
    SRCS "Wireless.c"
    INCLUDE_DIRS "."
    REQUIRES 
        driver
        esp_wifi
        nvs_flash
)