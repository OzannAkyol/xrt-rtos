set(XRT_PORT "host" CACHE STRING "Port to build: host")

add_library(xrt STATIC
        src/xrt_list.c
        src/xrt_thread.c
        src/xrt_kernel.c
)

target_include_directories(xrt
    PRIVATE src
    PUBLIC  inc
    PUBLIC  port
    PUBLIC  port/${XRT_PORT}
)

if(XRT_PORT STREQUAL "host")
    target_sources(xrt PRIVATE port/host/xrt_port_host.c)
    target_compile_definitions(xrt PUBLIC XRT_PORT_HOST)
else()
    message(FATAL_ERROR "Unknown XRT_PORT: ${XRT_PORT}")
endif()