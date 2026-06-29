set(TARGET Qt6VersitOrganizer)

set(PUBLIC_HEADERS
    qversitorganizerglobal.h
    qversitorganizerhandler.h
    qversitorganizerexporter.h
    qversitorganizerimporter.h
    qversittimezonehandler.h
)

set(PRIVATE_HEADERS
    qversitorganizerexporter_p.h
    qversitorganizerimporter_p.h
    qversitorganizerdefs_p.h
    qversitorganizerpluginloader_p.h
    qtimezones_p.h
    qversitorganizerpluginsearch_p.h
)

set(SOURCES
    qversitorganizerexporter.cpp
    qversitorganizerexporter_p.cpp
    qversitorganizerimporter.cpp
    qversitorganizerimporter_p.cpp
    qversitorganizerhandler.cpp
    qversitorganizerpluginloader_p.cpp
    qtimezones_p.cpp
)

set(PUBLIC_DIR ${CMAKE_CURRENT_BINARY_DIR}/include/QtVersitOrganizer)
set(PRIVATE_DIR ${PUBLIC_DIR}/private)
file(MAKE_DIRECTORY ${PRIVATE_DIR})

foreach(header ${PRIVATE_HEADERS})
   file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/${header} DESTINATION ${PRIVATE_DIR})
endforeach()

foreach(header ${PUBLIC_HEADERS})
   file(COPY ${CMAKE_CURRENT_SOURCE_DIR}/${header} DESTINATION ${PUBLIC_DIR})
endforeach()

add_library(${TARGET} SHARED
    ${SOURCES}
    ${PUBLIC_HEADERS}
    ${PRIVATE_HEADERS}
)

set_target_properties(${TARGET} PROPERTIES
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    PUBLIC_HEADER "${PUBLIC_HEADERS}"
)

target_include_directories(${TARGET}
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}
        ${CMAKE_CURRENT_BINARY_DIR}/include
        ${CMAKE_BINARY_DIR}/src/versit/include
        ${CMAKE_BINARY_DIR}/src/organizer/include
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/qt6/QtVersitOrganizer>
)

target_link_libraries(${TARGET}
    PUBLIC
        Qt6::Core
        Qt6::Gui
        Qt6::Sql
        Qt6Versit
    PRIVATE
        Qt6::CorePrivate
)

install(TARGETS ${TARGET}
    EXPORT Qt6PimTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/qt6/QtVersitOrganizer
)
