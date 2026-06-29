set(TARGET Qt6Versit)

set(PUBLIC_HEADERS
    qversitglobal.h
    qversitdocument.h
    qversitproperty.h
    qversitreader.h
    qversitwriter.h
    qversitcontactexporter.h
    qversitcontactimporter.h
    qversitcontacthandler.h
    qversitresourcehandler.h
)

set(PRIVATE_HEADERS
    qversitdocument_p.h
    qversitdocumentwriter_p.h
    qversitproperty_p.h
    qversitreader_p.h
    qversitwriter_p.h
    qvcard21writer_p.h
    qvcard30writer_p.h
    qvcardrestorehandler_p.h
    qversitcontactexporter_p.h
    qversitcontactimporter_p.h
    qversitdefs_p.h
    qversitcontactsdefs_p.h
    qversitcontactpluginloader_p.h
    qversitutils_p.h
    qversitpluginsearch_p.h
)

set(SOURCES
    qversitdocument.cpp
    qversitdocument_p.cpp
    qversitdocumentwriter_p.cpp
    qversitproperty.cpp
    qversitreader.cpp
    qversitreader_p.cpp
    qversitwriter.cpp
    qversitwriter_p.cpp
    qvcard21writer.cpp
    qvcard30writer.cpp
    qvcardrestorehandler_p.cpp
    qversitcontactexporter.cpp
    qversitcontactexporter_p.cpp
    qversitcontactimporter.cpp
    qversitcontactimporter_p.cpp
    qversitresourcehandler.cpp
    qversitcontacthandler.cpp
    qversitcontactpluginloader_p.cpp
    qversitutils.cpp
)

set(PUBLIC_DIR ${CMAKE_CURRENT_BINARY_DIR}/include/QtVersit)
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
    Qt6VersitConfig.cmake.in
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
        ${CMAKE_BINARY_DIR}/src/contacts/include
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
        $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}/qt6/QtVersit>
)

target_link_libraries(${TARGET}
    PUBLIC
        Qt6::Core
        Qt6::Gui
        Qt6::Sql
    PRIVATE
        Qt6::CorePrivate
)

set(CONFIG_INSTALL_DIR ${CMAKE_INSTALL_LIBDIR}/cmake/Qt6Versit)

write_basic_package_version_file(
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6VersitConfigVersion.cmake
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion
)


configure_package_config_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/Qt6VersitConfig.cmake.in
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6VersitConfig.cmake
    INSTALL_DESTINATION ${CONFIG_INSTALL_DIR}
    PATH_VARS CMAKE_INSTALL_INCLUDEDIR
)

install(TARGETS ${TARGET}
    EXPORT Qt6PimTargets
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/qt6/QtVersit
)

install(EXPORT Qt6PimTargets
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/Qt6Versit
    NAMESPACE Qt6::
    FILE Qt6VersitTargets.cmake
)

install(FILES
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6VersitConfig.cmake
    ${CMAKE_CURRENT_BINARY_DIR}/Qt6VersitConfigVersion.cmake
    DESTINATION ${CONFIG_INSTALL_DIR}
)
