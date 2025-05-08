if(CONFIG_OPENBMC_SAFECLIB)

    set(SAFECLIB_SRC_DIR ${ZEPHYR_CURRENT_MODULE_DIR})
    set(SAFECLIB_BUILD_DIR "${CMAKE_BINARY_DIR}/safeclib-build")
    set(SAFECLIB_INSTALL_DIR "${CMAKE_BINARY_DIR}/safeclib-install")
    file(MAKE_DIRECTORY ${SAFECLIB_INSTALL_DIR}/include/libsafec)

    add_custom_command(
        OUTPUT ${SAFECLIB_BUILD_DIR}/Makefile
        COMMAND ${CMAKE_COMMAND} -E make_directory ${SAFECLIB_BUILD_DIR}
        COMMAND ${CMAKE_COMMAND} -E make_directory ${SAFECLIB_INSTALL_DIR}
        COMMAND cd ${SAFECLIB_SRC_DIR} && ./build-aux/autogen.sh
        COMMAND
            cd ${SAFECLIB_BUILD_DIR} &&
            env CC=$ENV{CROSS_COMPILE}gcc
            AR=$ENV{CROSS_COMPILE}ar
            RANLIB=$ENV{CROSS_COMPILE}ranlib
            CFLAGS=-march=rv32imafdc_xtheade\ -mabi=ilp32d\ -Wno-error=dangling-pointer
            ${SAFECLIB_SRC_DIR}/configure --host=riscv64-unknown-elf --prefix=${SAFECLIB_INSTALL_DIR} --enable-static
        WORKING_DIRECTORY ${SAFECLIB_BUILD_DIR}
        DEPENDS ${SAFECLIB_SRC_DIR}/build-aux/autogen.sh
    )

    add_custom_command(
        OUTPUT ${SAFECLIB_INSTALL_DIR}/lib/libsafec-3.6.0.a
        COMMAND make -j 10
        WORKING_DIRECTORY ${SAFECLIB_BUILD_DIR}
        DEPENDS ${SAFECLIB_BUILD_DIR}/Makefile
    )

    add_custom_command(
        OUTPUT ${SAFECLIB_INSTALL_DIR}
        COMMAND make install
        WORKING_DIRECTORY ${SAFECLIB_BUILD_DIR}
        DEPENDS ${SAFECLIB_INSTALL_DIR}/lib/libsafec-3.6.0.a
    )

    add_custom_target(
        safeclib ALL
        DEPENDS ${SAFECLIB_INSTALL_DIR}
    )

    zephyr_library_import(libsafec
        ${SAFECLIB_INSTALL_DIR}/lib/libsafec-3.6.0.a
        )

    target_include_directories(libsafec INTERFACE ${SAFECLIB_INSTALL_DIR}/include/libsafec)

endif()