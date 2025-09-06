idf_component_register(SRCS "wifi_smartconfig.c" "main.c" "button.c" "xl9555.c"
                    INCLUDE_DIRS ".")


target_compile_options(${COMPONENT_LIB} PUBLIC "-Wno-format-truncation")