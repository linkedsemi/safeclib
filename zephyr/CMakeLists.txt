if(CONFIG_OPENBMC_SAFECLIB)

    set(SAFECLIB_SRC_DIR ${ZEPHYR_CURRENT_MODULE_DIR})
    set(SAFECLIB_BUILD_DIR "${CMAKE_BINARY_DIR}/safeclib-build")
    set(SAFECLIB_INSTALL_DIR "${CMAKE_BINARY_DIR}/safeclib-install")
    file(MAKE_DIRECTORY ${SAFECLIB_INSTALL_DIR}/include/libsafec)

    if(YOCTO_DEPENDENCY)
    set(TOOLCHAIN_PREFIX "${EXTERNAL_TOOLCHAIN}/bin/riscv64-unknown-elf-")
    else()
    set(TOOLCHAIN_PREFIX $ENV{CROSS_COMPILE})
    endif()

    add_custom_command(
        OUTPUT ${SAFECLIB_BUILD_DIR}/Makefile ${SAFECLIB_INSTALL_DIR}
        COMMAND ${CMAKE_COMMAND} -E make_directory ${SAFECLIB_BUILD_DIR}
        COMMAND ${CMAKE_COMMAND} -E make_directory ${SAFECLIB_INSTALL_DIR}
        COMMAND cd ${SAFECLIB_SRC_DIR} && ./build-aux/autogen.sh
        COMMAND
            cd ${SAFECLIB_BUILD_DIR} &&
            env CC=${TOOLCHAIN_PREFIX}gcc
            AR=${TOOLCHAIN_PREFIX}ar
            RANLIB=${TOOLCHAIN_PREFIX}ranlib
            CFLAGS=-march=rv32imafdc_xtheade\ -mabi=ilp32d\ -Wno-error=dangling-pointer
            ${SAFECLIB_SRC_DIR}/configure --host=riscv64-unknown-elf --prefix=${SAFECLIB_INSTALL_DIR} --enable-static
        WORKING_DIRECTORY ${SAFECLIB_BUILD_DIR}
        DEPENDS ${SAFECLIB_SRC_DIR}/build-aux/autogen.sh
    )

    add_custom_target(
        safeclib ALL
        DEPENDS ${SAFECLIB_INSTALL_DIR}
    )

    zephyr_library_named(libsafec)
    zephyr_library_add_dependencies(safeclib)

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
        ${SAFECLIB_BUILD_DIR}
        )

    zephyr_export_include_directories(${ZEPHYR_CURRENT_MODULE_DIR}/include
                                      ${SAFECLIB_BUILD_DIR}/include
                                      )
endif()