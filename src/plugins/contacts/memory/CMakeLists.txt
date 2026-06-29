set(TARGET qtcontacts_memory)

set(SOURCES
    qcontactmemorybackend.cpp
)

set(HEADERS
    qcontactmemorybackend_p.h
)

add_library(${TARGET} MODULE
    ${SOURCES}
    ${HEADERS}
)

target_link_libraries(${TARGET}
    PRIVATE
        Qt6::Core
        Qt6Contacts
)

target_include_directories(${TARGET}
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
        ${CMAKE_BINARY_DIR}/src/contacts/include
)

get_target_property(QT6_PLUGINS_DIR Qt6::Core LOCATION)

if(NOT DEFINED QT6_INSTALL_PLUGINS)
    get_target_property(QT6_CORE_LOCATION Qt6::Core LOCATION)
    get_filename_component(QT6_LIB_DIR ${QT6_CORE_LOCATION} DIRECTORY)
    set(QT6_INSTALL_PLUGINS ${QT6_LIB_DIR}/../plugins)
endif()

install(TARGETS ${TARGET}
    DESTINATION ${QT6_INSTALL_PLUGINS}/contacts
)

install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/memory.json
    DESTINATION ${QT6_INSTALL_PLUGINS}/contacts
)
