if(CONFIG_OPENBMC_SAFECLIB)
    zephyr_library_named(libsafec)

    zephyr_library_sources(
        # 内存相关函数
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/mem/memcpy_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/mem/memset_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/mem/memmove_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/mem/safe_mem_constraint.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/mem/mem_primitives_lib.c
        
        # 字符串相关函数
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/str/strcpy_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extstr/strcmp_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/str/vsprintf_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/str/vsnprintf_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/str/strnlen_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/str/strtok_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extstr/strstr_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/str/strcat_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/str/safe_str_constraint.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/str/sprintf_s.c
        
        # 扩展内存函数
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memccpy_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memcmp16_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memcmp32_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memcmp_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memchr_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memcpy16_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memcpy32_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memmove16_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memmove32_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memset16_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memset32_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memzero_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memzero16_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/extmem/memzero32_s.c
        
        # 其它函数
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/abort_handler_s.c
        ${ZEPHYR_CURRENT_MODULE_DIR}/src/ignore_handler_s.c
    )
    zephyr_library_include_directories(
        ${ZEPHYR_CURRENT_MODULE_DIR}/src
        )

    target_include_directories(zephyr_interface INTERFACE ${ZEPHYR_CURRENT_MODULE_DIR}/include)
endif()