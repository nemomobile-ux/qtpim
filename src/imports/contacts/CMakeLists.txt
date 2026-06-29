set(TARGET declarative_contacts)

set(SOURCES
    plugin.cpp
    qdeclarativecontactmodel.cpp
    qdeclarativecontact.cpp
    qdeclarativecontactcollection.cpp
    qdeclarativecontactdetail.cpp
    qdeclarativecontactfilter.cpp
    qdeclarativecontactsortorder.cpp
    qdeclarativecontactfetchhint.cpp
    qdeclarativecontactrelationship.cpp
    qdeclarativecontactrelationshipmodel.cpp
    details/qdeclarativecontactmoc_p.cpp
    filters/qdeclarativecontactfiltermoc.cpp
)

set(HEADERS
    qdeclarativecontactmodel_p.h
    qdeclarativecontact_p.h
    qdeclarativecontactcollection_p.h
    qdeclarativecontactdetail_p.h
    qdeclarativecontactfilter_p.h
    qdeclarativecontactsortorder_p.h
    qdeclarativecontactfetchhint_p.h
    qdeclarativecontactrelationship_p.h
    qdeclarativecontactrelationshipmodel_p.h
    details/qdeclarativecontactaddress_p.h
    details/qdeclarativecontactanniversary_p.h
    details/qdeclarativecontactavatar_p.h
    details/qdeclarativecontactbirthday_p.h
    details/qdeclarativecontactdetails_p.h
    details/qdeclarativecontactdisplaylabel_p.h
    details/qdeclarativecontactemailaddress_p.h
    details/qdeclarativecontactfamily_p.h
    details/qdeclarativecontactfavorite_p.h
    details/qdeclarativecontactgender_p.h
    details/qdeclarativecontactgeolocation_p.h
    details/qdeclarativecontactglobalpresence_p.h
    details/qdeclarativecontactguid_p.h
    details/qdeclarativecontactname_p.h
    details/qdeclarativecontactnickname_p.h
    details/qdeclarativecontactnote_p.h
    details/qdeclarativecontactonlineaccount_p.h
    details/qdeclarativecontactorganization_p.h
    details/qdeclarativecontactphonenumber_p.h
    details/qdeclarativecontactpresence_p.h
    details/qdeclarativecontactringtone_p.h
    details/qdeclarativecontactsynctarget_p.h
    details/qdeclarativecontacttag_p.h
    details/qdeclarativecontacttimestamp_p.h
    details/qdeclarativecontacttype_p.h
    details/qdeclarativecontacturl_p.h
    details/qdeclarativecontactversion_p.h
    details/qdeclarativecontacthobby_p.h
    details/qdeclarativecontactextendeddetail_p.h
    filters/qdeclarativecontactactionfilter_p.h
    filters/qdeclarativecontactchangelogfilter_p.h
    filters/qdeclarativecontactcollectionfilter_p.h
    filters/qdeclarativecontactdetailfilter_p.h
    filters/qdeclarativecontactdetailrangefilter_p.h
    filters/qdeclarativecontactidfilter_p.h
    filters/qdeclarativecontactinvalidfilter_p.h
    filters/qdeclarativecontactintersectionfilter_p.h
    filters/qdeclarativecontactrelationshipfilter_p.h
    filters/qdeclarativecontactunionfilter_p.h
    filters/qdeclarativecontactfilters_p.h
)

set(RESOURCES
    contacts.qrc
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
    ${CMAKE_CURRENT_SOURCE_DIR}/details
    ${CMAKE_CURRENT_SOURCE_DIR}/filters
    ${CMAKE_BINARY_DIR}/src/contacts/include
    ${CMAKE_BINARY_DIR}/src/versit/include
)

target_link_libraries(${TARGET}
    PRIVATE
        Qt6::Core
        Qt6::Gui
        Qt6::Qml
        Qt6Contacts
        Qt6Versit
)

install(TARGETS ${TARGET}
    DESTINATION ${QT6_INSTALL_QML}/QtContacts
)
