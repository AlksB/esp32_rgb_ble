idf_component_register(
    SRCS "rgb_ble.c"
    INCLUDE_DIRS "."
    REQUIRES nvs_flash led_strip bt
)
