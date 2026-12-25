# LVGL module build glue entry (omni side).
# File layout mirrors Zephyr's zephyr/modules/lvgl glue so the port files can
# later be migrated by renaming directories:
#   include/lv_conf.h, include/lvgl_*.h, lvgl*.c, input/*.c
# M22-3 adds the LVGL source list and those omni port files.
add_library(omni_module_lvgl INTERFACE)

if(CONFIG_LVGL)
    message(FATAL_ERROR
        "LVGL glue scaffold only: add the LVGL source list and omni port "
        "files (M22-3) before enabling CONFIG_LVGL.")
endif()
