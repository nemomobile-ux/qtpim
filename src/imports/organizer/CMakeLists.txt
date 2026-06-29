set(TARGET declarative_organizer)

set(SOURCES
    plugin.cpp
    qdeclarativeorganizeritem.cpp
    qdeclarativeorganizeritemdetail.cpp
    qdeclarativeorganizermodel.cpp
    qdeclarativeorganizeritemfilter.cpp
    qdeclarativeorganizercollection.cpp
    qdeclarativeorganizeritemsortorder.cpp
    qdeclarativeorganizerrecurrencerule.cpp
    qdeclarativeorganizeritemfetchhint.cpp
)

set(HEADERS
    qdeclarativeorganizermodel_p.h
    qdeclarativeorganizeritem_p.h
    qdeclarativeorganizeritemdetail_p.h
    qdeclarativeorganizeritemfilter_p.h
    qdeclarativeorganizerrecurrencerule_p.h
    qdeclarativeorganizercollection_p.h
    qdeclarativeorganizeritemsortorder_p.h
    qdeclarativeorganizeritemfetchhint_p.h
)

qt6_add_qml_module(${TARGET}
    URI QtOrganizer
    VERSION 1.0
    SOURCES
        ${SOURCES}
        ${HEADERS}
    RESOURCES
        ${RESOURCES}
    OUTPUT_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
)

target_include_directories(${TARGET}
    PRIVATE ${PRIVATE_INCLUDES}
    ${CMAKE_BINARY_DIR}/src/organizer/include
    ${CMAKE_BINARY_DIR}/src/versit/include
    ${CMAKE_BINARY_DIR}/src/versitorganizer/include
)

target_link_libraries(${TARGET}
    PRIVATE
        Qt6::Core
        Qt6::Gui
        Qt6::Qml
        Qt6Organizer
)

install(TARGETS ${TARGET}
    DESTINATION ${QT6_INSTALL_QML}/QtContacts
)
